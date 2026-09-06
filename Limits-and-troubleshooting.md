# Limits and troubleshooting

- FFmpeg not found: install FFmpeg and verify that `ffmpeg -version` works in a terminal.
- Startup failure: inspect `logs/startup_error.log`.
- Generation failure: preserve `logs/last_generation_error.log` and the corresponding output directory.
- Missing low-difficulty quality calibration is reported explicitly and does not mean equivalent thresholds were verified.
- Only the latest contextual V4 checkpoint is supported; legacy models are not loaded as fallbacks.
- Coverage applies to registered rules and path tables, not every unregistered play pattern.
