# Lessons learned in processing video, fast and cheap

This page tracks how the analyze (scene detection) and render pipeline
went from OOM-crashing, silently duplicating work, timing out, and
producing garbage clip boundaries to running reliably end-to-end on
large, real recordings — and what it took to get there, in the order
it actually happened. All fixes below were verified against real data
(actual production files, actual Fly machines, actual R2 objects), not
synthetic tests, unless noted otherwise. See `ROADMAP.md` in the main
repo for the full, unabridged writeups this page summarizes.

## 1. Getting `analyze` to survive the request lifecycle

Large uploads were hitting a Cloudflare edge `524` because
`POST /videos/:id/analyze` awaited the whole Fly job synchronously,
past the Custom Domain's ~100s edge-proxy timeout. Two "obvious" fixes
were checked and ruled out as actively unsafe rather than assumed to
work:

- `ctx.waitUntil()` has a hard 30-second cap after the response is
  sent — nowhere near enough for a multi-minute job.
- Having the worker respond immediately and keep working in the
  background was ruled out too: Fly's `auto_stop_machines` is based
  purely on active connection/traffic count, so the machine could be
  suspended mid-job with no open connection to notice — a silent
  failure worse than the loud one this was fixing.

**Real fix**: wired up the `scenestealer-jobs` Cloudflare Queue
(provisioned in infra weeks earlier, never consumed). `POST /analyze`
now just enqueues a message and returns immediately; a queue consumer
does the real Fly call and DB status update, with a 15-minute wall-time
ceiling instead of ~100s.

## 2. OOM and duplicate-run bugs, once jobs could run long enough to reach them

The queue consumer's own ~15-minute ceiling meant a genuinely long job
could get its message redelivered mid-flight by Cloudflare. Since the
worker was a single shared always-on-when-warm machine (not yet a
fresh machine per job), that redelivery started a **second, fully
concurrent pipeline** for the same video — two downloads, two
scene-detection subprocesses stacking memory on top of each other.
The eventual OOM (anon-rss ~3.7GB) came from that stacking, not one
memory-hungry step.

Three fixes:

1. **Duplicate-run guard** — an in-flight `Set` of `sourceVideoId`s in
   the worker process skips a redundant concurrent request instead of
   running a second pipeline.
2. **Malformed-response bug** — a truncated-but-HTTP-200 worker
   response was silently read as success (`body.error` came back
   `undefined` after a failed `JSON.parse`). Fixed to track parse
   success separately and treat a malformed body as failure.
3. **Streaming downloads** — `downloadFromR2` was pulling the entire
   file into memory as an `ArrayBuffer` and then copying it again via
   `Buffer.from()` before ever touching disk. Replaced with a version
   that streams the R2 response body straight to a file.

Separately, the worker's memory ceiling was bumped to 4GB (1GB → 2GB
still OOM'd), and a keep-alive stream (a bare newline every 20s) was
added once Fly's 60s idle-connection proxy timeout became the next
thing killing long jobs.

## 3. Waveform crashes on iOS Safari

`clip-editor.tsx` handed wavesurfer.js the raw `<video>` element with
no precomputed peaks, so it did its own full fetch of the entire file
plus a `decodeAudioData` pass — entirely separate from the video tag's
own streaming playback. Holding both the raw bytes and the fully
decoded PCM in one tab repeatedly crashed iOS Safari's content process.

**Fix**: the worker now extracts real waveform peaks server-side
during analysis (one extra cheap ffmpeg pass over the small mono audio
file already extracted for transcription) and uploads a few-KB JSON to
R2. The client now gates wavesurfer.js's creation on having fetched
real peaks instead of ever falling back to raw client-side decoding.

## 4. Making job completion authoritative, independent of any HTTP round-trip

Even after the fixes above, completion was still tied to a live HTTP
connection surviving the job's full duration — a job could finish real
work and never get its status written if that connection died first.

**Fix**: `runAnalyze` now writes `sourceVideos.status`/`analysisError`
to the database directly and authoritatively the moment it decides the
outcome, independent of any HTTP response. The dispatch side shrank to
dispatch-and-ack. As a belt-and-suspenders move, the worker was also
flipped to always-on for a time (trivial cost next to the failure mode
it closed) ahead of the bigger architectural fix in section 6.

Real per-run timing telemetry was added alongside this (the
long-dormant `jobs` table finally got used), and a completion email
via Resend was wired up but not yet fully turned on (needs a verified
sending domain).

## 5. Scene detection itself was just slow — root-caused to Dolby Vision HEVC

A 17-minute recording took over an hour with no crash to blame.
Confirmed directly by reading `/proc/<pid>/stat` for the live `ffmpeg`
process on the real Fly machine: the source was 10-bit HEVC with Dolby
Vision, and software-decoding that with no hardware acceleration is
extremely expensive — both scene detection and audio-energy detection
were each independently paying that full decode cost against the
original master file.

PySceneDetect's own `-d/--downscale` flag was checked and ruled out
(it already auto-downscales internally by default — an explicit flag
changes nothing) and a GPU compute instance was also considered and
rejected (PySceneDetect's CLI has no hardware-decode backend to
benefit from one; that would mean a custom `ffmpeg -hwaccel` pipeline,
a rewrite, not a config change).

**Real fix**: transcode once to a cheap 480p 8-bit H.264 proxy before
scene detection runs, and decode that instead of the master. Two bugs
surfaced on the first real run against real Dolby Vision footage: the
proxy was built with no audio track under the assumption both
detection steps would share it (broke audio-energy detection outright
— reverted that step to the original file, since it never actually
needed the proxy), and a missing `-pix_fmt yuv420p` let the encoder
silently inherit the source's 10-bit depth.

## 6. The proxy transcode was itself throttled — the real structural fix

Same `/proc/<pid>/stat` technique showed only ~24% utilization of one
core during the proxy transcode — `shared-cpu-2x` throttling under
sustained load, a Fly machine-tier mismatch, not a codec problem.

The naive fix (bump the always-on machine to a `performance` tier) was
deliberately rejected: with `/analyze` now dispatch-only, real CPU
need is bursty again, and an always-on dedicated-vCPU machine would
sit idle, fully billed, between uploads — directly against the goal of
controlling per-job compute cost as usage grows.

**Real fix**: Fly's Machines API spawning a disposable
`performance-2x` machine *per job* (analyze and render both),
`auto_destroy: true`, billed per-second only while it actually runs.
The always-on worker was retired entirely. Confirmed for real: core
utilization went from ~24% to ~108% (both cores genuinely in use), and
a transcode that previously took 30+ minutes and still hadn't finished
completed in 6.3 minutes.

Caught and fixed within minutes of the first deploy: a restart-loop
bug (the deploy's stub machine ran the image's default `CMD` with no
`JOB_TYPE` set, exited immediately, and Fly rebooted it forever until
`restart.policy = "never"` was added), and a spawned machine landing in
the wrong Fly region on one run (pinned to match the app's primary
region).

## 7. Data-quality bug: zero-length and duplicate clips

The first full end-to-end success (14.4 minutes total, down from
OOMing/timing out/never finishing the proxy step) surfaced several
clips with `startSec === endSec`. Root cause, found by reading
`snapToScenes`'s actual source: it independently snapped a candidate
highlight's start and end to whichever scene boundary was nearest to
*each*, with no guard against both landing on the same one — far more
likely to bite once the proxy's scene detection found only a handful
of distinct boundaries for a long, sparsely-cut video.

**Fix**: `endSec` now only considers boundaries strictly after the
snapped `startSec`, so the two can never collide or invert.

The fix appeared to fail completely on first verification (all 10
clips came back zero-length — worse than before). The real cause
wasn't the fix itself: the worker's Docker build pinned a dependency
to a mutable `#main` git ref, so Fly's remote-builder layer cache kept
reusing a stale `npm install` layer across three separate "successful"
deploys, none of which actually contained the fix. Pinned the
dependency to the exact commit SHA instead (matching this repo's own
SHA-pinning convention) and verified the fix was actually present in
the rebuilt image before re-testing. Second verification run: 10
clips, zero zero-length or inverted.

## 8. Large-file handling

Downloads were parallelized (6 concurrent ranged GETs instead of one
streamed GET) after measuring a single connection topping out around
90-100 Mbps on a real multi-hop path — not an R2 or Fly bandwidth
ceiling, a single-TCP-connection congestion-control ceiling. Verified
correctness before shipping: a single-range download and a parallel
2-chunk download of the same real 64MB span produced byte-identical
SHA-256 hashes.

A 5.38GB (~1 hour) stress test found two real bugs and confirmed a
clean run once both were fixed:

1. R2 (like S3) rejects any single `PutObject` over 5 GiB outright —
   added real multipart upload support (create/sign-part/complete/
   abort), with the client automatically switching to it above
   4.5GiB.
2. Every multipart part-upload request was reusing one Clerk auth
   token fetched at the very start of the upload; Clerk session tokens
   are short-lived (~60s) and meant to be refetched per call. Fixed by
   fetching a fresh token immediately before every request instead of
   caching one for the whole upload.

With both fixed: a real end-to-end run completed in ~29 minutes with
memory well controlled, producing 18 clips, zero bad boundaries —
confirming the `snapToScenes` fix held up on a much richer boundary
set, not just the earlier, smaller test video.

A second real upload surfaced two more real bugs plus a data-hygiene
gap:

- **Concurrent double-upload**: drag-and-drop had no in-progress
  guard (only the file `<input>` was disabled mid-upload), so a second
  drop of the same file during upload split real bandwidth between two
  concurrent attempts. Fixed by gating both entry points on upload
  status.
- **Orphaned R2 storage**: a direct `ListMultipartUploads` call found
  three incomplete multipart uploads with no matching database row,
  left behind by the two bugs above (before their fixes shipped). All
  three aborted directly against R2, confirmed clean via a second
  listing call. Added a check-duplicate-filename warning as a second
  line of defense beyond the concurrency fix itself.
- A separate, unrelated config drift was also caught while
  investigating: the web app's `DATABASE_URL` had silently diverged
  from the API's own value (no shared config between a Pages project
  and a Workers script) — resynced to the known-good value.

## Net result

A pipeline that used to OOM, silently duplicate work, time out, or
produce garbage clip boundaries now runs a genuinely long recording
(51+ minutes, multi-gigabyte source file) reliably end to end — with
every fix above confirmed against real production data and real
infrastructure, not assumed correct from a synthetic test or a green
CI run alone.
