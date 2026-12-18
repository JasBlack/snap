# Snap

Browser tool: grab still frames and clip sections from any video, at native resolution / fps / quality, or cut clips from any audio file in its own format. Everything runs locally — no uploads.

**Use it online: https://snap.jas.black** — or run it on your own machine:

## Run

Needs Node installed (nodejs.org) — nothing else.

- **Windows**: double-click `start.bat`
- **Mac**: open Terminal in this folder and run `sh start.command`
  (or `chmod +x start.command` once, then double-click it)
- **Anywhere**:

```
npx serve -l 8123 .
```

then open http://localhost:8123.

**Don't open index.html directly as a file** — frame grabs work, but clipping needs ffmpeg.wasm workers, which browsers block on `file://`.

## Use

- Drop any video anywhere on the page — always replaces the current one.
- FIRST / FRAME / LAST — instant still download at native resolution. Names: `videoname_frame_001.png`, incrementing.
- Right-click the timeline to drop in/out markers (or `I` / `O` keys), drag to adjust, then CLIP. Right-click a marker to delete its pair.
- **Multi-clip** (toggle in settings): mark as many in/out pairs as you like — CLIP exports every section as its own numbered file in one go, all together in one folder (see below).
- **SCENES**: finds every hard cut / camera change and turns each scene into a clip on the timeline (alternating purple/green). Then:
  - **Sensitivity** slider re-cuts instantly (no re-analysis).
  - Right-click the timeline or press `C` to add a cut (snaps to the nearest frame); right-click a cut to merge its two scenes; drag a cut to nudge both sides.
  - CLIP exports every scene as `videoname_scene_001.mp4`, `_002`, … in one pass.
- **Several clips arrive in one folder**, `videoname_clips/` (or `videoname_scenes/`). Chrome/Edge: you pick where once and the folder is created there (`_2`, `_3`… if it already exists). Safari, Firefox, Brave and phones: one `videoname_clips.zip` holding that folder (Safari unzips it automatically). A single clip is still a single file.
  - Speed: ~24× real time on 1080p mp4/mov (10 min analysed in ~25 s, memory stays flat). webm/mkv use ffmpeg's scene filter instead (slower).
  - Detects hard cuts; slow dissolves/fades between shots usually won't register — add those with `C`.
- **Audio files** (wav, mp3, m4a/aac, flac, ogg, opus, aiff, alac, wma, caf…): drop one in and it opens as a waveform. Mark and clip exactly as with video (multi-clip too); the arrow keys step 10 ms. Clips come out in the same format as the source — wav → wav, mp3 → mp3, flac → flac — with the same sample rate, channels and bit depth:
  - **WAV** is cut straight from the file at exact sample boundaries: no re-encode, bit-identical audio.
  - **FLAC, ALAC, AIFF, PCM**: re-encoded losslessly, bit-identical samples.
  - **MP3, AAC, Opus, Vorbis**: re-encoded with the same codec at the source's bitrate, starting on the exact sample you marked. (**Lossless copy** mode skips the re-encode but cuts on codec frames, so edges can move by up to ~0.1 s.)
  - Formats the browser can't play itself (AIFF and WMA in Chrome, for example) are converted to a preview first; the clips are still cut from the original.
- Long jobs (scene analysis, multi-clip export) have a CANCEL button.
- Clip modes (settings at bottom):
  - **Frame-exact** (default) — starts and ends on the exact frames you marked; outputs mp4. Uses WebCodecs (hardware encode, `lib/` demuxer+muxer) for mp4/mov sources — ~1s for a 10s 720p clip, ~5s for 4K. Other containers, rotated phone footage, or older browsers fall back to the ffmpeg.wasm encoder automatically (multithreaded when served with the COOP/COEP headers in `serve.json`).
  - **Lossless copy** — same format, fps, quality; instant; cuts snap to keyframes so the start may shift slightly earlier.
  - **GIF** — native resolution, two-pass palette (memory stays flat for long clips).
  - **Every frame (images)** — CLIP saves every frame inside the marked section(s) as images in the IMAGE format (PNG / JPEG / WEBP), at native resolution, all in one folder `videoname_frames/` (a `.zip` outside Chrome/Edge, as for multi-clip). Files are named by their frame number in the source, e.g. `videoname_frame_00024.png`; with several sections, `videoname_clip_002_frame_00053.png`. A section holds exactly the frames a clip of it would.
- Keyboard: Space play, ←/→ frame step, Shift+←/→ 1s, I/O mark, C cut, S save frame, Home/End, Esc clear marks.

ffmpeg.wasm is vendored in `ffmpeg/` (~64 MB, single- and multi-threaded cores) so clipping works offline.

## Hosting

Live at **https://snap.jas.black** (GitHub Pages). It's a static site with no backend, so it works on any static host. Videos never leave the visitor's browser.

## License

MIT with the Commons Clause, see [LICENSE](LICENSE): free to use, including on commercial work, but not to be sold or built into a paid product. Bundled third-party code (`lib/`, `ffmpeg/`, `coi-serviceworker.js`) keeps its own license.
