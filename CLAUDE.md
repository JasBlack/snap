# Snap

(Renamed from SnipSnap; "snip" became "clip" in all visible text and in exported names, `<name>_clip_001.mp4`. Code identifiers (`exportSnip`, `snipMode`, `btnSnip`, …) were left as they are. Internal ids keep the old name on purpose: `localStorage` key `snipsnap-settings-v2` — renaming would reset visitors' saved settings — and the `showDirectoryPicker` id `snipsnap`.)

Browser-only video tool: drop in any video and grab still frames at native resolution, clip marked sections, or auto-split the whole video at every scene cut / camera change. Audio files open as a waveform and clip into the same format (wav → wav, mp3 → mp3…). Everything runs client-side (WebCodecs + ffmpeg.wasm) — videos are never uploaded, so it can be hosted as a plain static site.

## Tech stack

- **No framework, no build step, no package.json.** One file, `index.html` (~1640 lines: inline CSS + vanilla JS).
- **WebCodecs** (browser `VideoDecoder` / `VideoEncoder`): fast, usually hardware-accelerated path for mp4/mov — frame-exact clips and scene detection.
- **mp4box.js 0.5.2** (`lib/mp4box.all.min.js`) — streaming mp4 demuxer.
- **mp4-muxer 5.1.5** (`lib/mp4-muxer.min.js`) — writes the output mp4s.
- **ffmpeg.wasm** — `@ffmpeg/ffmpeg 0.12.10`, `@ffmpeg/util 0.12.1`, `@ffmpeg/core` + `@ffmpeg/core-mt 0.12.6` (`ffmpeg/`). Fallback for webm/mkv, rotated phone video, lossless copy and GIF.
- All third-party code is **vendored** (no CDN at runtime) so it works offline and deploys as-is.

## Folder structure

```
index.html          the whole app (UI, styles, logic)
lib/                mp4box.js + mp4-muxer (vendored, minified); archivo-800.ttf (title font, OFL)
ffmpeg/             ffmpeg.wasm: single-threaded core, multithreaded core (-mt), loader + util (~64 MB)
serve.json          COOP/COEP headers for local `npx serve` (enables multithreaded ffmpeg)
vercel.json         same headers for Vercel hosting
start.bat           Windows launcher (npx serve on :8123 + opens browser)
start.command       macOS launcher (run with `sh start.command`; LF line endings required, enforced in .gitattributes)
coi-serviceworker.js coi-serviceworker 0.1.7 (MIT, vendored): adds COOP/COEP via a service worker where the host can't (GitHub Pages)
CNAME               custom domain for GitHub Pages
.nojekyll           serve files as-is on Pages (no Jekyll build)
.claude/launch.json Claude Code preview config (same serve command)
design/             UI exploration mockups (*.dc.html artboards + canvas.json); reference only, not used by the app
README.md           user-facing how-to
LICENSE             MIT + Commons Clause (the app itself; vendored libs keep their own licenses)
favicon.svg/.ico, apple-touch-icon.png  icons (purple + green clip split by a cut; touch icon is full-bleed, iOS rounds it)
og.png              1200×630 link-preview card (og:/twitter: meta in index.html use absolute snap.jas.black URLs)
```

### Map of index.html (search for these names)

| Area | Functions |
|---|---|
| Load / metadata | `loadVideo`, `probeFps` (exact fps from mp4 `stts`), `estimateFps` (timing fallback), `fitVideo` |
| Playback / timeline | `togglePlay`, `stepFrames`, `scrubSeek`/`applyScrub` (seek-chaining), `updateTimecode` |
| Markers / ranges | `addMark`, `renderMarks`, `linkedEdges`, `splitAt`, `clearMarks` — `state.ranges` = `[{a,b}]` seconds |
| Frame grabs | `captureFrame` (canvas → png/jpeg/webp at native res); clip mode `frames`: `exportFrames` → `framesWebCodecs` (mp4/mov) / `framesBySeeking` (fallback) |
| Shared mp4 plumbing | `demuxMp4` (streaming, edit-list aware), `openDecoder`, `videoDecoderConfig`, `editListOffsetUs` |
| Clip export | `exportSnip` → `snipWebCodecsMulti` (one pass, all ranges) → fallback `snipWasmRange` |
| Audio files | `isAudioFile` → `setAudioMode` (body class `audioMode`, `.vidOnly` hidden) → `audioLoaded` → `computePeaks` / `drawWave`; export `clipAudio` (`sliceWav` for WAV, else ffmpeg via `probeAudio` + `audioCodecArgs`); `audioPreview` for formats the browser can't play |
| Scene detection | `detectScenes` → `analyzeScenesWebCodecs` / `analyzeScenesWasm` → `pickCuts` → `applyScenes` |
| ffmpeg | `getFFmpeg` (MT if cross-origin isolated), `getFFmpegST` (single-threaded, for GIF), `ffmpegInput` (WORKERFS mount) |
| Jobs | `startJob` / `endJob` / `checkJob`, `Cancelled` (CANCEL button) |

## Commands

There is nothing to install or build. Node is only needed for the static file server.

```bash
# run locally (serve.json sends the COOP/COEP headers)
npx -y serve -l 8123 .
# then open http://localhost:8123
```

Windows: `start.bat`. macOS: `sh start.command`.

**Must be served over http(s).** Opening `index.html` via `file://` breaks clipping (browsers block the ffmpeg workers there).

Build: none. Deploy the folder as-is.

## Deployment

- Target: GitHub Pages at **snap.jas.black** (DNS: `CNAME snap -> jasblack.github.io` wherever jas.black's nameservers point).
- **Vercel**: `npx vercel --prod` — `vercel.json` already sends COOP/COEP.
- **GitHub Pages**: Settings → Pages → deploy from branch `main`, folder `/`. Pages can't send custom headers, so `coi-serviceworker.js` (first script in `index.html`) adds COOP/COEP; the first visit reloads once to activate it. It does nothing when the server already sends the headers (Vercel, `serve.json`). Keep "Enforce HTTPS" on — WebCodecs and service workers need a secure context.
- Largest file is 32 MB (under GitHub's 100 MB limit).

## Environment variables

None. The app has no backend, API keys or config. `.env.example` exists only to state that.

## Status

**Works (verified in Chrome on Windows with generated test videos):**
- Drag-and-drop anywhere replaces the current video; FIRST / FRAME / LAST grabs (`<name>_frame_001.png`, incrementing).
- Frame-exact clips via WebCodecs (~1 s for 10 s of 720p, ~5 s for 4K); lossless copy; GIF (two-pass palette).
- Multi-clip: many in/out pairs exported in one go.
- Scene detection: 5/5 known cuts found to the exact frame; 10 min 1080p analysed in ~25 s with flat memory (<90 MB); webm via ffmpeg fallback. Exported clips verified frame-by-frame at boundaries.
- Exact fps readout from the container; 4K scrubbing; Tactile Deck UI (purple/green).

**Untested / unverified:**
- Firefox. Safari and Brave on macOS work (user-reported, not yet checked at frame level).
- Phone layout (`@media (max-width:600px)`, checked only in emulated iPhone 14 / Pixel 7 Chromium, not on real devices): stacked and centred; on-screen IN / OUT keys (`#markIn`/`#markOut`, same as `I`/`O`, become CUT in scene mode), `+ VIDEO` key at the header's top left (`#newVideoBtn`, desktop too: filled purple like FRAME, as tall as the eye key), settings as a 2×2 card with switches. The opening page hangs from the top (`padding-top` in `svh`) instead of centring in `100vh`, which sat lower on iPhone than Android. `.forMouse` / `.forTouch` swap hint text on touch devices. The phone workspace is one screen tall (`min-height:0`, video wrap `flex:1`, min 120 px) so a vertical video shrinks to fit instead of pushing the keys off screen; key groups sit side by side, settings in one row; `touch-action:manipulation` stops double-tap zoom; `showFirstFrame` does a muted play + pause when no frame has decoded (black picture on iPhone, unconfirmed on a device). Shared with desktop: EXPORT CLIP left / EXTRACT FRAME right, AUDIO / MULTI-CLIP as green switches, FRAME filled purple and the same size as CLIP. IN / OUT keys are phone-only (tried on desktop, removed at the user's request).
- Multi-clip output (2+ clips) always lands in one folder `<base>_clips` / `<base>_scenes`: `showDirectoryPicker` (Chrome/Edge) → `newSubfolder` creates it inside the picked folder (`_2`, `_3`… if taken); anywhere else (Safari, Firefox, Brave, phones) → one `<folder>.zip` from `makeZip` (stored entries, CRC32, UTF-8 names, Zip64 past 4 GB), downloaded by `finishFolder` after the last clip, also on cancel or failure with the clips done so far. Verified in headless Chromium: zip path (picker removed), folder path (OPFS stub as the picked folder, existing name → `_2`), single clip unchanged; zip and forced-Zip64 zip pass `unzip -t` and Python `zipfile`; scene clips frame-exact at every boundary. Not verified: the real OS picker dialog, Safari's auto-unzip, and zip memory use: all clips stay in memory until the zip downloads, so a huge multi-clip export in Safari could run out.
- Real camera footage (VFR phone video, HEVC, 10-bit) — tests used ffmpeg `lavfi` sources.

**Known limitations:**
- Scene detection finds hard cuts; slow dissolves/fades usually don't register (user adds them with `C`).
- Lossless copy snaps the start to the previous keyframe (by design; frame-exact is the default).
- Hardware path passes audio through only if it's AAC; other audio codecs are silently dropped on that path.
- Rotated (phone) video skips the hardware path and uses slower ffmpeg.wasm.
- Browsers that can't decode a file's video codec (ProRes everywhere but Safari; HEVC in some Chromium builds, e.g. Brave) open it audio-only with no error event and `videoWidth` 0. `explainNoPicture` then names the codec (from the moov via `readMoov`; video track found by `hdlr` = `vide`, since mp4box files ProRes under "metadata") and says to use Safari/Chrome or export H.264 from QuickTime. No in-browser transcode for preview (too slow for 4K). H.264 profiles other than 8-bit 4:2:0 (High 10 `6e`, 4:2:2 `7a`, 4:4:4 `f4` in `avc1.PPCCLL`) play in Chrome/Brave's software decoder but never in Safari (Apple hardware decoder): Seedance exports High 4:4:4 (`avc1.f40020`, yuv444p, PCM audio), which plays and exports fine in headless Chromium. `explainNoPicture` names these profiles. A `<video>` error event (Safari refusing outright) now opens the workspace and shows the same panel instead of a toast.
- Clips from far into huge files are slow (~45 s for 2 s at the end of a 5.6 GB 1080p60 .mov in headless Chromium): `demuxMp4` streams from byte 0 instead of seeking to the keyframe before the range. Works, just slow — fix candidate.
- Black bars in a video are encoded in the file, not added by the app. A crop tool was discussed, not built.
- **Every frame (images)** (Dec 2026): clip mode `frames` ("EVERY FRAME (IMAGES)", hidden in audio mode) makes CLIP save each frame of each marked range in the IMAGE format into `<base>_frames` (picker folder in Chrome/Edge, else zip; even for one range). A range holds the frames a clip would: timestamps in [a − ½ frame, b − ½ frame). Names use the source frame number (`round(t·fps)`, ≥5 digits), with `clip_NNN_` / `scene_NNN_` when several ranges. `framesWebCodecs` decodes only the needed GOPs (unrotated mp4/mov), draws each VideoFrame to an OffscreenCanvas and closes it before `convertToBlob`; it keeps draining while `decoder.flush()` runs, or hardware decoders can stall. **Colour**: for video with no colour info, Chrome's player reads SD (<720 lines) as BT.601 but `VideoDecoder` gives BT.709 (greens 216 vs 255); `frameColorSpace` passes the player's guess as `colorSpace` in the decoder config, so images match the player and FRAME grabs (HD untagged = BT.709 in both). Anything else (webm, rotated phone video) → `framesBySeeking`: seek to the middle of each frame, wait for `seeked` and `requestVideoFrameCallback` (≤150 ms), draw the `<video>`. Export sets `userTouched`, else `estimateFps`'s 1.2 s restore rewinds the player to 0 mid-export (seen: one image was frame 0). Zip path asks first above 1500 images (all in memory). **Verified in headless Chromium** against ffmpeg-decoded source frames: mp4 (WebCodecs) and webm (seeking), 2 ranges, 19/19 images the right frame on 3 runs each (43–48 dB vs ~17 dB for neighbours); HD JPEG single range; rotated (90°) mp4 upright 360×640; OPFS stub as picked folder. Webm fps is estimated (23.976 for this 24 fps file), so its frame numbers could drift by one on long files. Not verified: Safari/Firefox, real footage, very long ranges.
- **Audio clipping** (Dec 2026): any audio file (by extension or `audio/*` type, plus .mp4/.mov whose moov has no video track) opens in audio mode: waveform in place of the picture (`#wave`, peaks decoded once via `OfflineAudioContext` at 3–8 kHz, skipped past 3 h / 768 MB), click/drag to seek, clip regions coloured like the timeline; fps fixed at 100 (10 ms steps, timecode's last field = hundredths); SCENES, EXTRACT FRAME, IMAGE, AUDIO and GIF hidden (a saved GIF mode acts as sample-exact). Export keeps the source format: WAV (PCM/float/A-law/µ-law/EXTENSIBLE) is sliced in JS at `round(t·rate)` with the fmt chunk copied (RF64, compressed WAV, >4 GB → ffmpeg); everything else ffmpeg.wasm with the same codec (pcm_*/flac/alac/wavpack/tta as is; mp3 → libmp3lame, aac, vorbis → libvorbis, opus → libopus at the probed bitrate; wmav/ac3/mp2 same), `-map 0:a`, `-f` from `AUDIO_MUXER` where the extension doesn't name the muxer. Seeking: mp3 output-seeks from the start (no index, input seek lands by byte estimate); others input-seek to 2 s before, then output-seek. **libopus crashes the wasm build on stereo above `-compression_level 4`** (both cores), so it runs at 4. WMA: encoder delay compensated by 2048 samples. Browser can't play it (AIFF, ALAC, WMA in Chromium): `audioPreview` makes a 16-bit WAV with ffmpeg (stereo ≤10 min, else mono 16 kHz; refused over 3 h) for playback and waveform only. **Verified in headless Chromium** (`ffmpeg lavfi` noise+sine, 20 s, single clip + 2-clip zip): WAV s16/s24 EXTENSIBLE/f32/RF64, FLAC 24-bit 96 kHz, ALAC 24-bit, AIFF bit-identical to the source samples with exact length; MP3 CBR/VBR, AAC (m4a and audio-only mp4), Opus, Vorbis start at sample offset 0 (cross-correlation), same codec/rate/channels; AAC decodes up to one 1024-sample frame long in ffmpeg (container duration is exact); WMA within ~8 samples, length rounded down to 2048-sample frames. Lossless copy cuts on codec frames (mp3 +35 ms, vorbis −57 ms in the test). Not verified: Safari/iPhone (waveform `OfflineAudioContext` rates, file picker with `audio/*`), real-world files, very long files.

**Verified for Pages (headless Chromium, server without COOP/COEP):** service worker makes the page cross-origin isolated; webm scene detection + frame-exact export on the multithreaded ffmpeg core cut 3 scenes at the exact frames.

**Unfinished / ideas:** crop region for frames/clips; ML shot detection (e.g. TransNetV2) for dissolves.

## Decisions & gotchas

- **Frame-exact is non-negotiable** for this user. Every export/detection change must be verified at frame level (compare output first/last frames against the source at the boundary), not just by duration.
- **ffmpeg.wasm loading**: do NOT pass `classWorkerURL` (forces a module worker without `importScripts` → "failed to import ffmpeg-core.js"). The vendored dir was renamed `vendor/` → `ffmpeg/` because Chrome kept serving cached worker scripts without COEP headers.
- **ffmpeg.wasm thread caps**: always prepend `WASM_THREADS` (`-threads 4 -filter_threads 1`). ffmpeg defaults to one thread per core, which exhausts the MT core's fixed pthread pool and hangs (seen on a 32-core machine). `-threads` binds to the next input/output, so extra `-i` and outputs need their own cap.
- **GIF** runs on the single-threaded core (`getFFmpegST`): png/gif encoders wedge the MT worker after exit. Palette is two-pass because one-pass `split/palettegen` buffers every frame and OOMs wasm.
- **Edit lists**: mp4s from ffmpeg and many cameras have an `elst` offset; `demuxMp4` subtracts it so timestamps match the `<video>` element. Without it clips start ~2 frames off.
- **moov at end of file**: mp4box jumps ahead to find it; `demuxMp4` then rewinds to read samples. Memory stays flat either way.
- **Scene scoring**: frames → 64×36 on the GPU, 64 per tile-sheet readback (4× faster than per-frame `getImageData`, bit-identical). Score = 0.5 × RGB-histogram distance + 0.5 × luma pixel distance. `pickCuts`: score ≥ floor AND ≥ median of previous 8 frames + margin, min 0.4 s between cuts. Scores are cached per file so the sensitivity slider is instant.
- **Hardware encode** is H.264 High (`avc1.640034`); bitrate scales by resolution (6/10/16/34 Mbps, ×fps/30).
- **UI rendering**: the page background is a flat `#232427` + the family dot grid (option B: 16 px apart, ~2 px dots, white at 12/255, the same as the family's `dotgrid` tile) drawn once into the fixed `#bg` canvas by `bakeBackground` (redrawn on resize). `--keyface` on keys is a pre-dithered bitmap from `paintGradient` (8×8 Bayer). Neither is a live CSS gradient — Chrome re-dithers CSS gradients on every redraw and on macOS the bands shimmered constantly, even on the idle landing page (a composited `body::before` layer did not fix it). The playhead rAF loop only runs while the video plays. Playhead moves via `transform`, not `left`.
- **Selects** use `appearance:none` plus a small SVG chevron (`background-image`). Without it Safari (macOS and iOS) draws its own glossy native select that ignores the app's colours.
- Settings persist in `localStorage` key `snipsnap-settings-v2`.
- **Family rules (Nov 2026)**: one interface purple `#8b6cff` (`--mark`, marker glows; rgba `139,108,255`), green `#39ff88`. Filled purple marks keep a gradient `#8b6cff` → `#c855f5`: clip regions on the timeline, the CLIP key, the progress fill. Right-click any setting (sensitivity slider, image/clip-mode selects, AUDIO / MULTI-CLIP, also via their labels) returns it to its page-load value (saved settings included) and fires the same `input`/`change` events. The `#shortcuts` bar is the family key-hint bar (as in Align): raised `kbd` chips + one lowercase word each, from the real `keydown` handler, "right-click a setting resets it" on the right; hidden on touch phones. No numbered step badges (no easy mode). **Family eye**: one animated JAS.BLACK eye (bare, 26 px) at the right-hand end of the header (`.jb-menu-wrap`, from the shared snippet); it opens a menu with the Updates sign-up (POSTs to `https://jas.black/subscribe.php`, `from=snap`), Support on Ko-fi and jas.black. The header is a `1fr auto 1fr` grid across the full window width (no max-width, Dec 2026: the user wants the eye in the corner on every screen size): title centred, eye right; `+ VIDEO` sits in the left-hand cell (desktop and phone). The eye sits in a family key tile (34 px, eye 25 px; 32 / 24 on phones), the same in every family tool (`family eye key` CSS). On the opening page the header shows only the eye. The keydown handler ignores events from `.jb-menu-wrap`, and an Escape that closes the menu stops there (marks stay). No after-export "tag me" message (`jbAfterExport`): creative tools only. Under COEP (coi-serviceworker) the sign-up needs jas.black's CORS reply; a failure only shows the menu's error note.
- **Testing approach**: generate ground-truth clips with local ffmpeg, e.g. `ffmpeg -f lavfi -i "testsrc2=duration=20:size=1280x720:rate=24" ...`, concatenate different sources for known cut points, load via `fetch` + `loadVideo(new File(...))` in the browser console, and stub `downloadBlob` to capture outputs.
