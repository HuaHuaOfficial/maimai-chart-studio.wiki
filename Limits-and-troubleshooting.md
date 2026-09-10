# Limits and troubleshooting

- FFmpeg: 1.1.0 bundles `tools/ffmpeg/ffmpeg.exe`. If the environment still reports FFmpeg missing, verify that file first; a system `PATH` installation is only a fallback.
- Disabled audio play button: Studio playback uses a normalized 320 kbps MP3 cache instead of trusting the filename extension. Inputs named `.mp3` but actually containing AAC/MP4 are normalized before playback.
- Browser audio uses HTTP Range. The local server should return `206 Partial Content`, `audio/mpeg`, and a valid `Content-Range`. Restart the Studio if an older local runtime is still open.
- BGA preview failure: 1.1.0 no longer asks the browser to decode the original MP4. Bundled FFmpeg extracts a static JPEG, so high-bitrate 4K60 or browser-incompatible MP4 packaging does not affect the original `pv.mp4` output.
- Wrong BGA thumbnail: remove the corresponding cache under `logs/studio_previews` and select the video again. The original BGA is never modified.
- Cover/BGA cleared after choosing new audio: this is intentional to prevent assets from a previous song from leaking into a new request.
- Automatic song IDs are protected by a cross-process lock so concurrent Studio instances do not receive the same generated ID.
- `no allowed factor ids` / `budget_exhausted`: outer resume refreshes the local per-tick candidate episode while preserving the global session candidate cap. A hotspot reaching its 64-candidate local limit should no longer disable every later recovery round.
- Startup issues: inspect `logs/startup_status.json` and the Studio logs.
- Generation issues: preserve the request JSON, logs, and any created output directory for reproducibility.
- Only charts with complete CUDA Harness ACCEPT, a matching permit, and an identity-preserving Simai round trip are published; SOFT findings alone are not publication failures.
- The release uses the fixed current contextual V4 / joint WHAT / relational WHERE production chain and does not silently load legacy model fallbacks.
- Coverage is limited to registered version capabilities, route tables, and contact semantics; it does not claim every unregistered play pattern is modeled.