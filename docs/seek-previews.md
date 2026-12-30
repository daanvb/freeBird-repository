# Experimental seek preview images

Release versions are app **1.8.289**, Player **0.1.54** and Android preview
decoder **0.2.0**. Android's persistent-session implementation is described in
[the session implementation notes](seek-preview-session-prototype.md).

## Unreleased adaptive playback-buffer scheduling

Kodi Omega/Piers exposes an absolute cached position through
[Player.GetProperties](https://kodi.wiki/view/JSON-RPC_API/v14.2.0).
Its GUI progress-cache label rounds to an integer, while JSON-RPC supplies
a numeric percentage. On a two-hour film the previous half-percent safety
deduction could remove 36 seconds from the estimated available buffer.
The new asynchronous probe uses paired playback and cache percentages when
the coarse estimate is low. It rejects invalid/delayed samples, unrelated
playheads and non-normal playback, ages samples conservatively, and never
blocks the service or queues overlapping native calls. Rounded telemetry
remains the conservative fallback.

With precise evidence, freeBird reserves eight seconds of estimated playback
headroom plus a one-second measurement margin and sample age. A foreground
picture may start with ten seconds of adjusted headroom using a two-second
job deadline, growing to the existing five-second limit as the buffer
increases. Remote socket time is bounded by the same deadline. A failed
short attempt may use the existing one retry if it cached new data; otherwise
it cools down until headroom improves or a later attempt is due. During
buffering, seeking, fast-forward/rewind or stale/low telemetry, new reads
stop and cached pictures remain available. After a playhead jump the worker
waits for fresh buffer evidence, with a bounded fallback window for builds
without usable precise RPC data.

Native index preparation requires five seconds of fresh evidence with at
least 18 seconds of adjusted headroom when precise telemetry is available
(the original 25-second requirement remains for coarse estimates).
Once the index is warm, the worker can generate nearby keyframes during
ordinary playback, with at most one speculative picture every eight
seconds. Focus replaces background work immediately. Speculative bandwidth
is bounded to 16 MiB in a rolling minute, including preparation, with one
picture's allowance reserved; the existing aggregate 64 MiB/60-second and
8 MiB/picture limits remain. That accounting survives decoder recreation.

A synthetic two-hour timeline with a rounded cache value of 50% formerly
blocked previews despite 14 seconds of observed headroom. The new scheduler
generated during unpaused playback, cancelled an active job when the buffer
fell below its reserve, and resumed after refill. A two-second decoder budget
produced four prepared 4K HEVC thumbnails in 0.340–0.500 seconds each, charging
256 KiB per picture at 150 ms origin latency and 2 MiB/s.

In a separate 20-second host playback test with a shared 2 MiB/s origin,
index preparation and one nearby picture both completed while playback
continued at 1.005× real time; the control ran at 1.002×. Maximum decoder
progress gaps were 0.323s with preview work and 0.299s without it.
These are synthetic tests, not proof of a guaranteed physical-device
buffer level. Kodi cache settings are unchanged and bandwidth shortages
can still require preview work to wait.

## Unreleased shared native decoder 0.2.2 optimisation

The Android/Google TV/Fire TV/Shield and CoreELEC native libraries now use
the same high-resolution preview optimisation. Standalone keyframes above
1080p omit in-loop filtering before scaling to the existing 384×216 image;
low-resolution pictures retain normal filtering. No second hardware decoder
is opened, and the existing memory-retirement and I/O budgets remain.

Alternating three rounds of five synthetic 4K HEVC targets on each QEMU
ARM architecture produced these median decode-phase timings:

| Architecture | Before | After |
| --- | --- | --- |
| ARMv7 | 549.3 ms | 504.8 ms |
| AArch64 | 423.5 ms | 349.2 ms |

Mean absolute RGB difference across five scaled pictures was 0.20–0.27
levels out of 255. A final AArch64 repeat measured 407.2 to 359.9 ms. These are 8–18% decode-phase gains in emulation,
not a device benchmark or a guarantee about all video contents.

The previous eight-stream demuxer limit rejected synthetic MKV and MP4
remuxes with one video, four audio and ten subtitle tracks. Both now generate
correct pictures. Up to 64 streams are permitted; a 65th sentinel makes
truncated lists fail cleanly. Only the chosen video stream is decoded.
A separate decoder-client regression also found that a failed preparation
could retain a stale result after close, preventing preparation for the
next source. Native source retirement now clears that exact owner's result
while retaining protection for replacement playback.

All four Android and four CoreELEC packages are prepared at version 0.2.2.
The shared software changes do not require a device-specific acceleration
API. Android hardware acceleration remains a candidate for a physical-device
experiment: [MediaCodec's concurrent-instance capacity](https://developer.android.com/reference/android/media/MediaCodecInfo.CodecCapabilities#getMaxSupportedInstances())
is an upper bound, and actual capacity can be lower while the main player
decodes 4K. No second hardware decoder is enabled in this release candidate. Physical Android runtime and playback testing are still required.

## Unreleased CoreELEC persistent decoder 0.2.2

The existing Android native index/session decoder now builds for CoreELEC
Kodi 21 (Omega) and 22 (Piers), with ARMv7 hard-float and AArch64 variants.
The native addon is requested when previews are explicitly enabled; an
installed/enabled native decoder takes priority, and FFmpeg Tools remains
available if the native addon is absent, disabled or cannot initialise.
The existing opt-in setting, source eligibility, single worker, cancellation,
preparation gate, time limits and network budgets remain in effect.

All four packages pass ELF architecture, Linux platform tag, Kodi ABI, glibc
2.36 ceiling, symbol export and ZIP validation. The QEMU ARM harness generated
64 small H.264 and 10-bit HEVC pictures in MKV/MP4 with verified timestamps,
scene colours, index reuse and lease renewal. The 8.20 GB synthetic MKV and
24-second 4K HEVC fixture also succeeded across eight distant/backward
selections for each ARM architecture. At 150 ms origin response delay and
2 MiB/s shared throughput, the prepared large MKV selections took
0.312–0.410 seconds and 256 KiB charged per new picture after about 1.1 seconds
of index preparation. The prepared 4K HEVC selections took 0.676–1.018 seconds
and 256 KiB each, after about 0.44 seconds of preparation.

For comparison, the host FFmpeg 5.1 executable backend timed out at all four
distant positions in the same large MKV, charging 6.5 MiB per attempt. It
completed the four 4K pictures in 0.905–4.340 seconds, charging approximately
7.71 MiB total. The native 4K path charged about 1.25 MiB including preparation.
This is a synthetic data/read comparison using the host executable and
QEMU ARM native libraries, not a physical CoreELEC speed measurement.
See the [build and verification instructions](../companion/vfs.freebird.preview/README.md).
The packages have not been installed or published.

## Unreleased scrub scheduling improvements

Opening the scrubber can start decoder discovery immediately, including during
the initial five-second background warmup. Playback eligibility, the background
warmup and the existing per-picture/rate budgets still apply.

When the dialog follows the normal playhead, an in-flight preview can finish
while the selected time advances up to five seconds. Explicit remote moves
retain the 300 ms settle window and cancel obsolete work. For a selected
position whose speculative background decode failed, the foreground worker can
try immediately within the existing read allowance.

Offline scheduling regressions cover early foreground startup, moving
playhead and recovery after background failure. Physical-device latency and
playback impact need verification.

## Unreleased cache efficiency and external implementations

[service.trickplay](https://github.com/jonnypuma/service.trickplay) uses a
cached nearby picture until its requested sprite cell becomes available. It
also recommends individual fast seeks for Amlogic, high-resolution and remote
files; its sidecar generator is intended for library files and excludes
HTTP/plugin streams. [Jellyfin](https://github.com/jellyfin/jellyfin/blob/master/MediaBrowser.Model/Configuration/TrickplayOptions.cs)
supports server-side keyframe-only generation and hardware-assisted extraction.
[mpv Thumbfast](https://github.com/po5/thumbfast) keeps a thumbnail process alive
and seeks by keyframe while the cursor moves. [Stremio Origin](https://github.com/stremio-origin/androidtv/blob/8ef1d29417ba75b4b88ad300d31bfb336f09175c/src/core/seekprev.h)
uses the source keyframe index and prioritises the selected position.

freeBird already uses keyframe-only extraction and a persistent indexed
decoder on Android. The CoreELEC executable backend still opens FFmpeg for
each uncached picture. The native CoreELEC extension described above reuses the Android session architecture.
Server-generated image tiles are attractive when the exact source supplies
them, but ordinary freeBird HTTP MKV/MP4 sources do not generally include them.

This change adopts progressive cache display. A previously generated picture
up to ten seconds earlier can show immediately, with its actual timestamp in
the caption. A stationary explicit selection still requests a closer frame
within the existing five-second generation window, including during seek
settling. An unpaused playhead following normal playback reuses the cached
picture for up to ten seconds, avoiding extra decoder invocations. The
five-second extraction deadline, rolling bandwidth budget and player
eligibility remain in force.

The cache worker now accounts for committed JPEG bytes and scans the whole
cache only at startup, when the size limit is exceeded, or during active
generation at one-minute intervals. In the offline regression, thirty
consecutive picture commits require zero further global scans under the
size limit; exceeding the cap triggers immediate trimming. The existing
seven-day expiry and 64 MiB storage cap remain.

All 132 preview-related and 25 scrub tests pass, including fallback/refinement,
seek settling and cache accounting. No device timings or native build were
performed for this change.

## 1.8.289 CoreELEC preview speed

The user confirms the 1.8.288 timeout fix works on the Ugoos. This follow-up
reduces waiting before FFmpeg can consume source data. The executable backend
now delivers up to 32 KiB as each charged 512 KiB range arrives. At most two
validated upstream responses remain open, matching the two proxy reader slots;
this avoids repeatedly reopening ranges when FFmpeg overlaps a seek connection.
All responses close before local decoding, on cancellation and between jobs.

Cache entries retain contiguous received prefixes. Resuming a prefix requests
only its remaining suffix, with the existing If-Range validator. Every requested
range is charged in full before opening, including abandoned/failed responses;
no reservation is refunded. The five-second job limit, 8 MiB picture allowance,
8 MiB conservative block-cache ceiling and 64 MiB/60-second rolling limit stay.
The existing single timeout retry also recognises growth of a cached prefix.
A trickling header must supply all eight identification bytes before use.

Subprocess waiting wakes on completion while rechecking cancellation/deadlines
at most every 40 ms. The decoder, filter and encoder remain single-threaded.
Additional decode threads consumed more CPU without a reliable speedup in the
isolated check; smaller fixed ranges caused a later-position timeout. Neither
change is included. Native Android readers/packages remain unchanged.

In two alternating rounds with shared throughput, all sixteen generated frames
and four cached selections pass. Median times (buffered -> incremental) are
2.001 -> 1.323s for the first selection, 1.301 -> 0.844s at the next keyframe,
4.141 -> 4.183s near the final GOP, and 1.162 -> 1.141s on a backward seek.
This is roughly a one-third gain for the first two positions, with effectively
unchanged later/backward positions. Cached selections need no downloads.

All 3,337 app tests, 127 focused preview checks and 17 metadata checks pass.
Five real-executable tests produce 35 pictures, including identical buffered/
incremental pixels and timestamps. Python 3.8 runtime grammar and source/feed
history safety audits pass.

Use `tools/benchmark-executable-preview.py --fixture
/output/coreelec-preview-proof/hevc-4k.mkv` in the isolated build container to
compare readers, alternating their order. It serves the synthetic fixture at
150 ms response latency with one shared 2 MiB/s throughput limit and verifies
independent keyframe timestamps. Repeated cached selections perform no decoding
or downloads. The separate executable verifier compares decoded pixels and
actual timestamps between buffered and incremental readers for H.264/HEVC in
MKV/MP4 and 4K HEVC. Real Ugoos speed and foreground playback contention remain
device checks; this does not promise uniformly fast previews on every source.

## 1.8.288 CoreELEC executable timeout follow-up

The Ugoos/CoreELEC photo on the latest app shows attempt 2 timing out at five
seconds: 2.8 seconds reading, 3.5 MB received, seven reads and fourteen cache
hits. The user identifies the source as 4K Dolby Vision; its container and exact
installed FFmpeg build are unknown. No device or private sync data was accessed.

The executable path's `-skip_frame nokey` can leave the first decoded keyframe
buffered while FFmpeg reads later GOPs. A synthetic 24-second 3840x2160 10-bit
HEVC/B-frame MKV reproduces two timeouts with FFmpeg 6.1.1. At 150 ms range latency
and 2 MiB/s, the retry spends 2.432 seconds reading, receives 3 MiB and hits the
cache thirteen times. This is a similar reproduced mechanism, not proof of the
device's exact cause. Restricting probing or adding low-delay/nobuffer flags alone
did not fix this fixture. FFmpeg documents its [probing and buffering options](https://ffmpeg.org/ffmpeg-all.html#Format-Options).

The executable fix copies one compressed video packet into a temporary
Matroska clip, then decodes that clip to EOF so the frame is drained immediately.
Both subprocesses share the original five-second deadline, 8 MiB read allowance,
rolling budget and cancellation predicate. Only the first sees the bounded
loopback proxy; the second can read only the generated local clip. Proxy handlers
are drained between stages. No original address or credentials enter subprocess
arguments. Logs are consumed with bounded memory and never retained; only the
numeric copied-packet timestamp is used. Metadata and chapters are omitted.

The timestamp is captured before remuxing, because negative edited-MP4 preroll
can otherwise become an invented zero timestamp. Up to two half-second seek
backtracks share the same job budget when MOV selects a future presentation
frame. Unknown/negative timestamps, future frames and pictures more than five
seconds before the selection are rejected. One early edited-HEVC fixture still
returns no preview safely; later positions succeed. This is not a promise of
universal edited-MP4 coverage.

The first streamed 4K preview now takes 1.995s / 2,020,459 charged bytes; repeat
0.409s / zero new bytes. A final-GOP request takes 4.118s / 4.5 MiB, so device CPU
or slower origins can still reach the unchanged ceiling. Four real-executable
tests pass, covering 25 successful pictures, independent keyframe timestamps,
scene colours, edited timelines, safe preroll rejection and charged timeout.
Temporary clips are removed on every normal exit; cache maintenance removes
abandoned known clips after sixty seconds without touching active/unknown folders.

Reproduce in the isolated build container with `tools/verify-executable-preview.py
--four-k /output/coreelec-preview-proof/hevc-4k.mkv`. The supplied fixture must be
synthetic. Use 24 seconds of `testsrc2` at 3840x2160/12 fps, libx265 ultrafast,
10-bit YUV, keyint/min-keyint 60, scenecut 0 and four B-frames, plus AAC audio.
The tool also generates small synthetic H.264/HEVC MKV/MP4 fixtures itself.
CoreELEC 21's official [FFmpeg Tools recipe](https://github.com/CoreELEC/CoreELEC/blob/coreelec-21/packages/addons/addon-depends/ffmpegx/package.mk) builds FFmpeg 6.0.1 with default muxers enabled, consistent with the required Matroska output. The installed device binary has not been inspected.

Actual Ugoos recovery, installed FFmpeg compatibility, Dolby Vision colour and
foreground playback contention remain unverified. Native Android packages and
Player remain unchanged by this app update.

## Historical 1.8.286 / decoder 0.1.3 update notes

Update to freeBird **1.8.286** (Player remains **0.1.54**) and, on Android,
the matching **freeBird preview decoder 0.1.3**, then restart Kodi and enable
**Playback → Seek preview images (experimental)** in freeBird settings.
It is off by default and stays local to the device. **Press OK to seek** makes
testing easier: Left/Right selects a position, OK commits it, and Back cancels.
The existing release-to-seek mode still works; generating a picture never delays
or changes the requested seek.

Decoder **0.1.3** addresses another reproduced timeout: Matroska header parsing
downloaded embedded fonts/cover art before it could seek to the video frame.
An explicit, disabled-by-default option in the private FFmpeg build skips those
payloads after validating element bounds. Unknown attachment sizes are rejected.
Loopback requests and short forward reads are bounded to 32 KiB using
[FFmpeg's HTTP options](https://ffmpeg.org/ffmpeg-protocols.html#http); this also
avoids open-ended responses continuing to feed discarded data. The existing
512 KiB remote cache blocks and all deadlines/data/retry limits remain.

A synthetic 1080p file with 6 MiB of embedded font data timed out on both the
first attempt and retry with 0.1.2. At 150 ms per request and 2 MiB/s response
throughput, 0.1.3 produces the first picture in 1.925s, a repeat in 0.063s and a
new tail frame in 0.470s. Tests with 6/12 MiB attachments skip the interior ranges
and check the frame colour and timestamp. Both new regressions reject 0.1.2;
all 13 native tests pass on each SDK. Ten isolated Kodi 20.5 seeks with embedded
fonts pass in 0.205–0.455s. These are synthetic host results. The user's latest
Shield photo still shows a five-second reading timeout with about 7.3 MB received;
we do not know whether that source contains attachments, and recovery remains
unconfirmed. No device logs/private sync data were accessed.

Decoder **0.1.2** fixes two reproduced failures. First, a decoded keyframe could
remain buffered while the helper continued reading later GOPs; it now drains
that one picture using [FFmpeg's draining API](https://ffmpeg.org/doxygen/trunk/group__lavc__encdec.html).
Second, the bundled Matroska seeker scanned the remaining clusters when selecting
its last indexed cue. An opt-in `AVFMT_FLAG_FAST_SEEK` patch permits the known
preceding keyframe directly for backward preview seeks. Missing entries, broken
cues and ordinary seeks retain their existing fallback. The helper enables this
only for Matroska, inside its private FFmpeg build; Kodi's main-player FFmpeg and
CoreELEC's executable backend are unchanged.

The expanded long-GOP/B-frame regression now passes for MKV and MP4, including a
cold request after the final indexed keyframe, cache-warmed repeats and exact
preceding timestamps. With 150 ms range latency, a cold MKV 22s request returned
the 20s frame in 0.516s using about 1.2 MB. Ten isolated Linux Kodi 20.5 requests
at varied positions, including repeated end seeks, all returned correct frames
in 0.114-0.178s. These are host results, not measured Shield performance. The
previous local failure gate is resolved; the earlier one-off 12s miss was not
reproduced in those runs, so it is not independently attributed to this fix.

**Update only the installed preview decoder to 0.1.3, then restart Kodi.**
The app stays on 1.8.286 and Player on 0.1.54. The five-second/8 MiB picture limits,
rolling read allowance, cancellation and retry policy all remain. The original
FFmpeg source archive plus the exact patch and build scripts are distributed
with the matching sources. Patch-specific build caches and a CMake fingerprint
check prevent accidental reuse of an unpatched FFmpeg build.

## Decoder availability

On **Fire TV and Shield running Android Kodi 21/22**, enabling the setting requests
the matching `vfs.freebird.preview` package from the freeBird repository. Kodi
handles installation; accept its prompt and keep the repository enabled. The
worker uses this native library through Kodi VFS, with no external executable or
FFmpeg Direct dependency. Four packages cover Kodi 21/22 and ARMv7/AArch64;
selection uses Kodi's process architecture. From 1.8.280, these are on-demand
addons rather than app-manifest imports: Kodi no longer lists incompatible
platform variants as unavailable during the app update. The matching installed
decoder is checked for enabled state; turning previews on enables it if disabled
and shows a confirmation. If already enabled, a confirmation still appears.
The player picks up a completed installation on its next local discovery retry.

Version 0.1.1 fixes a one-second native loopback timeout that could expire while
Python was still waiting for the stream. In Kodi's addon updates, update both
freeBird and its installed preview decoder; an app-only update leaves the old
native timeout in place. Restart Kodi after the decoder update so it loads the
new library. The app still works with the older decoder, but that timeout fix
requires 0.1.1.

**CoreELEC/LibreELEC and desktop** use an executable FFmpeg with HTTP,
Matroska/MP4, the source's video codec, scaling and JPEG encoding. Discovery checks
PATH and `tools.ffmpeg-tools/bin/ffmpeg` / `tools.ffmpeg/bin/ffmpeg` in Kodi's addon
directory. `tools.ffmpeg-tools` is an **on-demand** addon,
because the package is supplied by CoreELEC/LibreELEC rather than universally
available on Kodi devices. When previews are enabled in freeBird's Playback
settings on these distributions, freeBird asks Kodi to install that addon if no
executable is available. The device's repository must be enabled; Kodi handles
repository selection, download and any installer prompts. Installation requested
does not mean installation succeeded. A local ten-second discovery retry picks
up the executable during the current playback session without restarting Kodi.
The service never initiates installation or enables addons. Use freeBird's own
Playback settings for setup; Kodi's native addon settings do not run that action.

Missing/unsupported decoders leave the normal timeline available. freeBird never
downloads binaries directly or changes executable permissions. The package layout
is confirmed by [CoreELEC's FFmpeg Tools build](https://github.com/CoreELEC/CoreELEC/blob/coreelec-21/packages/addons/tools/ffmpeg-tools/package.mk).

The user has confirmed installation and some 4K pictures on Fire TV/Kodi 22;
their 1.8.281 photos also show sparse previews and a per-picture read limit.
Shield, CoreELEC FFmpeg Tools setup, reliable 4K coverage, CPU/RAM, playback
smoothness and HDR thumbnail colour still need device tests.
The Android helper initially supports H.264/HEVC in MKV/MP4 and has no HDR tone
mapping. Missing decoders, unsupported media or failed extraction retain the
normal seek timeline. The investigation below records the earlier design work;
the integrated 1.8.279 path supersedes its prototype-only descriptions.

## Quick device test

1. If not already enabled successfully on 1.8.280, turn previews off and on in
   freeBird Playback settings. Let Kodi
   install or enable the decoder. On CoreELEC keep its
   device repository enabled; on Android keep the freeBird repository enabled.
2. Start a direct MKV/MP4 movie or episode. Pause for a few seconds, open the seek
   bar, and move Left/Right. Try **Press OK to seek** to inspect before jumping.
3. Check pictures appear, broadly match their labelled times, and cached pictures
   return quickly when revisiting a position. Cold/remote frames can take longer.
4. Change direction quickly, press Back, seek with OK, stop, and play another
   episode. Check for wrong-title pictures, hangs, crashes or playback stutter.
5. Turn previews off to compare playback. Report device/Kodi version, codec and
   whether the issue happens on a cold or previously previewed position. No
   account details or private stream URLs are needed.

When no images are available, the seek bar now shows a fixed status message for
missing/disabled decoders, loading failure, waiting for playback, frame failure
or a temporary read cooldown. Version 1.8.281 additionally distinguishes
timeouts, failed stream reads, inconsistent byte ranges, unsupported containers
and per-picture byte limits. No media address or raw exception is displayed.
Version 1.8.285 adds a timeout readout because the user still reports a timeout
on Shield after installing decoder 0.1.1 and restarting Kodi. It shows whether
the initial header was being opened, an upstream read was active, or the app
was waiting for a frame with no upstream read active. It also shows total and
upstream-read time, actual bytes received (including partial responses), range
request/cache-hit counts, and attempt number. These are per-attempt values,
captured before cancellation and cleanup. **Waiting for frame is not proof of
CPU-bound decoding**: it also includes native parsing, seeking and scheduling.
Cached reads count separately and do not inflate received network bytes.
The bounded, fixed fields live only in the playback status mailbox and timeout
label; there is no new disk log, diagnostic upload or private-source capture.
Send a photo of the expanded message after reproducing the failure. This release
does not change deadlines, byte limits, retries or decoder binaries, and does
not claim to resolve the remaining real-device timeout.
An isolated Linux Kodi 20.5 runtime reproduced `System.HasAddon=true` with
`enabled=false` and a failing VFS open. The production settings function enabled
that addon through Kodi JSON-RPC, after which the production Python/VFS decoder
extracted a synthetic H.264 frame at 2.0 seconds. The test uses the host helper
and an injected Android selector; it does not certify the Android loader or Fire
TV rendering. Unit regressions cover state checking and failure reporting.

The app also requires `resource.uisounds.appletv` 0.0.2, the all-platform
[AppleTv UI Sounds pack in Kodi's official repository](https://kodi.tv/addons/omega/resource.uisounds.appletv/).
Kodi resolves it when installing/updating freeBird. Select **AppleTv UI Sounds**
in Kodi's interface sound settings to use it; dependency installation preserves
the current sound selection and volume. Sound assets are not copied into our ZIP.

Version 1.8.286 shares cancellation/eligibility checks between the decoder poller
and range-reader threads for 100 ms, instead of calling Kodi's GUI APIs for every
poll and cached block. A retired playback still cancels immediately through its
stop event; selection/buffering changes are rechecked after that short interval.
Kodi's [condition check](https://github.com/xbmc/xbmc/blob/60b9c6b0f7fe7bbb932f7140b4662627f94d7400/xbmc/interfaces/legacy/ModuleXbmc.cpp)
and [window property read](https://github.com/xbmc/xbmc/blob/60b9c6b0f7fe7bbb932f7140b4662627f94d7400/xbmc/interfaces/legacy/Window.cpp)
acquire GUI locks. In isolated Linux Kodi 20.5, a synthetic 1080p H.264 preview
using the real native VFS adapter and Kodi calls took 0.317/0.338s before versus
0.126/0.119s with shared checks (19 checks reduced to one). These are host results,
not measured Shield speeds. The latest Shield photos show 5.0s elapsed, 0.8s
reading, 0.2 MB received, one range read and 20 cache hits; they do not establish
which remaining stage stalled. This app-only change keeps decoder 0.1.1 and all
read/decode limits unchanged. Retry the same source and target after updating.

## Pipeline and responsiveness

- `lib/seek_preview.py` owns one cancellable worker in the existing service. Only
  owned movie/episode playback in the companion skin is eligible. Background startup waits
  five seconds; opening the scrubber can start decoder discovery immediately.
  Low/unknown buffer, buffering, resume recovery and native seeking suspend generation. A paused or local file can generate without a network buffer.
- The dialog exchanges a hashed source identity, session token and latest target
  through window properties. It performs no media I/O. New targets replace the
  plan and cancel obsolete reads; cached nearby frames stay immediately available
  in a small dialog memory catalogue. Polling is 50 ms in the worker and 100 ms
  in the existing painter; there is no thumbnail wait on remote callbacks.
- From 1.8.283, foreground work requests the selected whole second after 300 ms
  without a target change. It does not round to ten-second buckets or prefetch
  neighbouring positions. Cached pictures remain immediate. Background work
  uses nearby ten-second buckets with the adaptive 16 MiB rolling-minute allowance
  described above; there is no distant whole-film scan.
  One decoder runs at a time with one decode/filter thread. There is no second player.
- `core/seek_preview.py` seeks FFmpeg directly to a keyframe and produces a maximum
  384×216 JPEG. A loopback adapter permits two overlapping range connections from
  that decoder to avoid blocking a seek behind the previous connection. It shares
  an 8 MiB read cache, serialises upstream reads, and uses the existing reader's
  authentication, redirect stripping and range/validator checks. Raw source URLs
  never enter decoder arguments, published properties, cache names or logs.
  Since 1.8.282, a 32 KiB loopback send buffer limits speculative read-ahead while
  the decoder is parsing a header or seeking. An isolated Linux slow-consumer
  test reduced fetched data from 2.5 MiB to 0.5 MiB. Actual buffering varies by OS;
  frame limits and the rate limit have distinct messages.
- Read budgets are 8 MiB/five seconds per picture. Version 1.8.283 replaces the
  permanent 64 MiB playback cap with 64 MiB in any rolling 60 seconds. Failed
  and cancelled reads remain charged. When too little allowance remains for
  a complete picture, new decoding cools down and resumes automatically as
  charges expire; cached pictures remain available. Cumulative accounting
  stays intact, and playback does not need to restart.
  Version 1.8.284 lets preview sockets use the remaining frame deadline instead
  of the chapter reader's two-second socket limit; chapter reads retain their
  previous limit. Native decoder 0.1.1 likewise uses the five-second job deadline
  rather than failing after one second waiting for the loopback proxy. A focused
  timeout that cached new blocks gets at most one automatic retry after 150 ms.
  Both attempts remain individually bounded and count toward the rolling rate
  limit; changing target or closing the scrubber cancels the pending retry.
  No cached progress means no automatic retry. A slow cold position can therefore
  take roughly ten seconds across both attempts, while cached JPEGs remain immediate.
  Since 1.8.281, reads use 512 KiB blocks instead of 128 KiB to amortise HTTP
  request latency; the 8 MiB cache and other limits are unchanged. A synthetic
  streamed 4K/10-bit HEVC MKV with 300 ms latency per range request exceeded the
  five-second deadline with 128 KiB blocks. With 512 KiB, cold frames at 0s/4s
  completed in 2.13s/3.34s (7/11 requests) on the development host. This does not
  establish Fire TV latency, HDR colour accuracy or the user's exact failure.
  Cancellation checks run during reads and every 40 ms while decoding; an active
  network request may take up to its two-second socket timeout to finish. Playback
  and UI threads never join it. Per-picture failures back off for 60 seconds.
- JPEGs are committed atomically under `profile/seek-previews/<source hash>/`.
  Storage is capped at 64 MiB and seven days, pruned during use. Switching a file,
  duration or playback session invalidates mailbox ownership. Signed URL changes
  intentionally miss the disk cache. Off stops work and keeps existing cached files.

The single fixed preview introduced in 1.8.282 now labels the same selected
second as the main seek bar. When the keyframe differs, its actual time follows
in parentheses, such as **1:49 (frame ≈ 1:48)**. Only keyframes at or before the
selection are displayed. Newly generated frames must be within five seconds;
the unreleased cache fallback above can briefly show a previously generated
frame up to ten seconds earlier with its actual timestamp. Future or more
distant frames leave the fixed preview box empty. Errors belong to their requested position, so moving
away from a timed-out target does not carry its error to the next target.
Cold 4K positions may still take seconds to generate or exceed the unchanged
five-second/per-frame byte limits; long GOPs can lack a sufficiently close frame.
No alternate film copy is selected. HLS/DASH, live TV, inputstream/DRM playback,
network filesystem schemes and servers without valid byte ranges are excluded.
HDR/Dolby Vision thumbnail colours are not tone-mapped or certified. Large-frame
software decoding and high-bitrate files may hit budgets or be unsuitable for
low-memory devices; native performance remains unverified.

## Verification and device acceptance

Focused regressions: `python tools/run-audit-tests.py test_seek_preview
test_player_scrub test_player_controls test_file_chapters test_file_chapter_cache
test_audit_player test_settings_page` (run as one command).

Real-decoder smoke: `python tools/verify-seek-previews.py --ffmpeg /path/to/ffmpeg`.
Pillow is required on the test host only. This generates three coloured scenes,
extracts and checks six frames from local H.264 MKV and ranged HTTP MP4, and reports
uncached extraction and cached mailbox latency. It never accesses user media.

Before enabling by default, validate native Kodi rendering, sustained Left/Right,
direction reversal, Back/Stop/episode replacement, five-second timeouts, no-range
servers, storage pressure, 4K CPU/RAM load and buffering on CoreELEC, Fire TV and
Shield. Measure cold/warm remote latency and playback buffer drain against the
feature disabled. This development change does not install or publish anything.

## Platform investigation — 18 November 2026

**Recommendation:** retain the executable backend for CoreELEC/LibreELEC and
desktop testing. For Android, first prove a minimal native Kodi addon can install,
load, decode and cancel on the target devices. Prefer a dedicated thumbnail
library with a narrow versioned interface over depending on FFmpeg Direct's
internal FFmpeg symbols. Keep the existing UI, scheduling and range/cache limits.
This recommendation is based on source and package inspection, not an Android
runtime test. No helper has been built, installed or enabled by this investigation.

### What FFmpeg Direct actually provides

The [official Omega listing](https://kodi.tv/addons/omega/inputstream.ffmpegdirect/)
supplies ARMv7 and AArch64 Android builds. Its [Omega interface](https://github.com/xbmc/inputstream.ffmpegdirect/blob/Omega/src/StreamManager.h)
and [Piers interface](https://github.com/xbmc/inputstream.ffmpegdirect/blob/Piers/src/StreamManager.h)
provide stream packets, playback seeking, chapters and timeshift operations, with
no thumbnail request/result interface. The [build configuration](https://github.com/xbmc/inputstream.ffmpegdirect/blob/Omega/depends/common/ffmpeg/CMakeLists.txt)
explicitly disables the `ffmpeg` and `ffprobe` programs. Adding this dependency
cannot make our present subprocess decoder work.

However, **direct reuse of its native internals is not impossible**. Both official
21.3.8 Android ZIPs were downloaded to ignored research storage and inspected as
data, without loading their libraries. Each contains one
`libinputstream.ffmpegdirect.so` and no `ffmpeg`/`ffprobe` executable. Both export
14 selected FFmpeg functions, including `avformat_open_input`, `av_seek_frame`,
`av_read_frame`, `avcodec_find_decoder`, `avcodec_open2`,
`avcodec_send_packet` and `avcodec_receive_frame`, plus `ADDON_Create`.

Neither binary exports `sws_getContext`, `sws_scale`, `avcodec_version`,
`avformat_version`, `av_version_info` or `avcodec_configuration`. Its dynamic
dependencies are `libm.so`, `libdl.so`, `libc++_shared.so` and `libc.so`, not
separate FFmpeg libraries. Function exports alone do not prove a particular
decoder/encoder works or that Android can resolve all dependencies in our caller.
A bridge could potentially use those exports plus separate scaling/encoding, but
would need verified FFmpeg structure layouts, loader/lifetime handling and version
gates. The source dependency changes from [FFmpeg 6.0 on Omega](https://github.com/xbmc/inputstream.ffmpegdirect/blob/Omega/depends/common/ffmpeg/ffmpeg.txt)
to [9.0.2 on Piers at inspection](https://github.com/xbmc/inputstream.ffmpegdirect/blob/Piers/depends/common/ffmpeg/ffmpeg.txt).
These internal exports are not the addon's compatibility contract. Avoid Python
`ctypes` structures tied to one build in production; mistakes can crash Kodi.

Reproducible package identity (links are those from the official listing):

| Package | ZIP bytes | SHA-256 |
| --- | ---: | --- |
| [21.3.8 Android ARMv7](https://ftp.halifax.rwth-aachen.de/xbmc/addons/omega/inputstream.ffmpegdirect%2Bandroid-armv7/inputstream.ffmpegdirect-21.3.8.zip) | 11,647,753 | `54550ce557adca6747d5883c2c85c4a7cf1fe6d43e459bdcbeae13c7c7443389` |
| [21.3.8 Android AArch64](https://ftp.halifax.rwth-aachen.de/xbmc/addons/omega/inputstream.ffmpegdirect%2Bandroid-aarch64/inputstream.ffmpegdirect-21.3.8.zip) | 11,391,357 | `26b0f54cfd1964ab78c802a218c2bd6053d959cdee1f65ddc8d6145807efdc80` |

Verification used a Python standard-library ELF section/dynamic-symbol reader,
then independently checked both files with pyelftools: ELF class/machine,
defined global/default-visible selected symbols, missing scaling exports and
`DT_NEEDED` libraries. Both checks passed. Temporary ZIPs, inspection scripts and
pyelftools are development-only, not addon dependencies or release payloads.
Piers was source-inspected; no Piers binary equivalence is claimed.

freeBird's own `lib/live_tv_playback.py:resolve` currently selects
`inputstream.adaptive`. The presence of FFmpeg Direct on a device does not mean
this Live TV path invokes it. No Live TV route was changed.

### Android packaging is possible without an executable

Android's [API 29 execution restriction](https://developer.android.com/about/versions/10/behavior-changes-10#execute-permission)
specifically prevents directly executing files in writable app storage under
the stated OS/target conditions. It is not evidence that all native Kodi addons
are impossible. Kodi's [Android addon loader](https://github.com/xbmc/xbmc/blob/Omega/xbmc/addons/binary-addons/AddonDll.cpp)
copies addon libraries to `special://xbmcaltbinaddons/`, with a
`KODI_ANDROID_LIBS` fallback; its [shared-library loader](https://github.com/xbmc/xbmc/blob/Omega/xbmc/cores/DllLoader/SoLoader.cpp)
uses `dlopen`. The Android handling is also present in current Kodi master.

A native addon therefore has an established loading route worth testing. One
possible supported Python-to-native bridge is a [Kodi VFS addon](https://github.com/xbmc/xbmc/blob/Omega/xbmc/addons/kodi-dev-kit/include/kodi/addon-instance/VFS.h)
with a private preview protocol: the Python service requests bounded JPEG bytes
through Kodi's filesystem API on its worker. The follow-up below proves this
interface in a host harness; actual Kodi routing, instance lifetime and thread
behavior still need device validation before adoption. A bare `.so` in a Python addon would need its own
loader integration; Kodi's binary-addon path does not automatically apply to it.

Build a small FFmpeg library from pinned upstream source, with MKV/MP4 demuxing,
H.264/HEVC software decoding, scaling and JPEG output initially. Keep its FFmpeg
symbols private so it cannot collide with Kodi or FFmpeg Direct, and expose only
the small helper interface. Preserve applicable source/license materials when
distributing builds; use [FFmpeg's build/license guidance](https://ffmpeg.org/legal.html).
Do not copy Stremio Origin's native binary into freeBird.

Produce Android ARMv7 and AArch64 packages selected for **Kodi's process ABI**,
not just the processor model. Match the Kodi addon ABI and Android minimum SDK;
validate the runtime dependencies and page alignment. Android's [ABI guide](https://developer.android.com/ndk/guides/abis)
and [page-size guide](https://developer.android.com/guide/practices/page-sizes)
describe these build constraints. Fire TV here means Fire OS devices running
Android Kodi; this does not establish support for Vega OS devices. Package/feed
support and actual device installation remain work to do; the follow-up below
adds isolated development builds.

### Alternatives compared

| Route | Finding | Decision |
| --- | --- | --- |
| CoreELEC/LibreELEC FFmpeg Tools | Their [package recipe](https://github.com/CoreELEC/CoreELEC/blob/coreelec-21/packages/addons/tools/ffmpeg-tools/package.mk) installs executable tools under `bin/`; this fits our prototype. | Keep optional; validate the installed build on each target distribution. It is not an Android package. |
| Stock FFmpeg Direct | Android binaries contain useful FFmpeg exports, but no supported thumbnail API or scaling exports checked above. | Possible research bridge, not a drop-in dependency. Prefer a controlled helper to tracking private internals. |
| Extend/fork FFmpeg Direct | We could add a separate preview interface/worker and required conversion code. | Technically plausible, but requires maintaining native builds and separating preview lifetime from playback. No advantage yet over a small dedicated addon; do not replace the user's installed addon. |
| Kodi thumbnail API | [Video thumbnail loader](https://github.com/xbmc/xbmc/blob/Omega/xbmc/video/VideoGeneratedImageFileLoader.cpp) calls [ExtractThumbToTexture](https://github.com/xbmc/xbmc/blob/Omega/xbmc/cores/VideoPlayer/DVDFileInfo.cpp), choosing one third of the file or a chapter start and forcing software decoding. | Can supply coarse chapter previews, not arbitrary seek positions in an unchanged source. The ordinary video-image route also depends on Kodi's extract-thumbnail setting. |
| Small sample clips + Kodi thumbnail API | Inference: reconstruct a bounded local MKV containing a selected random-access frame/group, then ask Kodi's `image://video@...` loader for its thumbnail. | Worth a limited proof of concept before committing to native packaging. Requires new container/index handling and tests for decoder reordering/EOF, texture-cache cleanup, CPU and cancellation. No working backend demonstrated; one isolated keyframe is not guaranteed to produce a picture. |
| RenderCapture / another Python Player | [RenderCapture](https://github.com/xbmc/xbmc/blob/Omega/xbmc/interfaces/legacy/RenderCapture.h) captures the active player; Python [seekTime](https://github.com/xbmc/xbmc/blob/Omega/xbmc/interfaces/legacy/Player.cpp) seeks the application player. | Capturing already-watched positions is possible, but does not provide future frames. Do not seek the visible player to make previews. |
| Android MediaMetadataRetriever | [getScaledFrameAtTime](https://developer.android.com/reference/android/media/MediaMetadataRetriever#getScaledFrameAtTime(long,int,int,int)) offers keyframe choices on API 27+, with older unscaled frame APIs. | An Android/JNI bridge or companion app is needed. Codec/container coverage, blocking calls, headers/range behavior and resource contention need testing. Not a guaranteed hardware-accelerated shortcut or directly callable Kodi Python API. |
| Companion Android app | Can bundle FFmpeg or use Android media APIs in a separate process. | Fallback with better crash isolation, but adds installation, IPC/authentication and service-lifecycle work. Not required merely because the executable backend is unsuitable. |
| Existing trickplay images/server | [Jellyfin](https://github.com/jellyfin/jellyfin/blob/master/Jellyfin.Api/Controllers/TrickplayController.cs) exposes generated tiles; [service.trickplay](https://github.com/jonnypuma/service.trickplay) reads/generates sidecars using external FFmpeg for generation. | Excellent when images already correspond to this file. No universal source of thumbnails for arbitrary freeBird streams. A PC/NAS generator adds a separate server dependency. |
| Title-based thumbnail service | [Seekr](https://seekr.tv/) advertises title-ID/duration lookup returning WebVTT and sprites. No authenticated API was tested. | Avoid as the default: availability and exact-cut alignment are unverified, and it adds a service/key and disclosure of viewing selections. Its illustrative latency is not our benchmark. |

### How to make the eventual backend responsive

[Stremio Origin's preview scheduler](https://github.com/stremio-origin/androidtv/blob/8ef1d29417ba75b4b88ad300d31bfb336f09175c/src/core/seekprev.h)
prioritises focused keyframes and caches pictures. Its [native build](https://github.com/stremio-origin/androidtv/blob/8ef1d29417ba75b4b88ad300d31bfb336f09175c/tools/build-ffmpeg.sh)
embeds selected FFmpeg components; it is not installing an FFmpeg command through
Kodi. The transferable design is indexed range reads, a warm decoder and cache,
latest-target priority, and backing off when playback needs resources.

For freeBird, retain one background decoder and immediate cached display. Avoid
opening/probing the full source anew per thumbnail where a warm session can be
reused. Read the index once; bound fetched data; return the actual decoded frame
timestamp so the approximate label reflects the image. Do not substitute another
cut merely because its title and duration match. Start with one software decoder
thread and no concurrent hardware decoder; test any hardware path separately.
Scaling to 384x216 does not cap memory needed to decode a 4K frame.

A native in-process worker cannot safely be force-killed like our current child
process. Use cooperative I/O interruption, deadlines and bounded packet/decode
work; [FFmpeg's interrupt callback](https://ffmpeg.org/doxygen/8.1/structAVIOInterruptCB.html)
addresses blocking I/O, not an unconditional CPU-decode timeout. Reject stale
results immediately and prevent an old worker from overlapping a new session.
Native crashes still affect Kodi; this is a tradeoff against a separate process.

Next proof-of-concept gates, before claiming support or changing dependencies:

1. Reproduce the native loader path with an inert version/capability request on
   Kodi 21/22, ARMv7 and AArch64. No playback replacement or automatic installation.
2. Extract synthetic H.264/HEVC scenes from local MKV/MP4 and bounded ranged HTTP,
   verify scene colours and actual timestamps, then test malformed/oversized input.
3. Exercise seek reversal, Stop, Back and episode replacement while extraction is
   busy; test no-range servers, expired requests and short reads. A wrong/stale
   image must never escape a retired session.
4. On a representative Fire TV, Shield and CoreELEC device, compare feature off/on
   for render latency, cold/warm preview latency, peak RAM, CPU and playback stalls.
   Include 4K HEVC 10-bit/HDR/DV and a constrained network. Investigate colour
   conversion separately; a decoded frame is not proof of correct HDR thumbnails.
5. Target cached display within 100 ms and remote handlers within 50 ms at p95;
   these are proposed acceptance targets, not measured device results. Cold
   extraction has no instant guarantee. Misses should leave a nearby cached image
   or normal timeline, never block a seek. Retain the existing five-second/byte
   budgets until evidence supports changing them.

At the investigation stage, only the source review and two Android package
inspections above were run. The follow-up proof below adds native builds and host
tests; Android runtime validation is still outstanding. The earlier Windows smoke
timings remain Windows-only. AppleTv GUI sounds
remain an independent, all-platform resource dependency and require no decoder.

### Native helper proof (18 November follow-up)

`companion/vfs.freebird.preview/` now contains an isolated native VFS addon and a
development Python client. It embeds a minimal upstream FFmpeg library, exposes
bounded asynchronous requests, and reads through the existing authenticated
loopback range adapter. No FFmpeg Direct internals or Android executable are
required. The player does not select this backend yet; no dependency/default
setting was changed in this follow-up.

Four local Android development packages were built: Kodi 21/Omega and 22/Piers,
each for ARMv7 and AArch64. Their different global addon ABI requirements are
derived from pinned SDKs. ELF validation checks machine/class, 16 KiB load-segment
alignment, no text relocations, only libc/libm/libdl dynamic dependencies, and
exactly the three Kodi addon entry-point exports. Stripped ZIPs are approximately
1.48 MB (ARMv7) and 1.73 MB (AArch64), including license notices.

The actual shared addon passed seven host integration tests through Kodi's C ABI
with both SDKs and the same minimal FFmpeg 9.0.2 source configuration used for
Android. These check 12 real H.264/HEVC 10-bit SDR frames across MKV/MP4, frame
timestamps/aspect, invalid input, job replacement/cancellation, stale IDs, a
trickling-response deadline, malformed media and oversized dimensions. A separate
helper ASan/UBSan run against system FFmpeg passes with fatal sanitizer errors.
The existing preview/dependency/package regression selection passes 28 tests.

This proves native builds and host extraction, not an installed Android backend.
Each job still opens its own demuxer/decoder; warm context/index reuse remains
future work. CoreELEC retains the executable backend and would need its own Linux
ARM toolchain/package for this helper. Real Kodi loading, client/VFS routing,
playback integration, HDR colour, CPU/RAM and device latency remain open gates.
See [the component guide](../companion/vfs.freebird.preview/README.md) for protocol,
reproducible commands, pins, exact limits and device-validation steps.
