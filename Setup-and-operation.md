# Setup and operation

1. Use Windows 10/11, an NVIDIA GPU, a CUDA-enabled PyTorch build compatible with the driver, and Python 3.11 or newer.
2. Run `pip install -r requirements.txt`.
3. Double-click `启动生成器.pyw`.

FFmpeg is bundled with 1.1.0 at `tools/ffmpeg/ffmpeg.exe`, so no separate installation or `PATH` setup is normally required. A system FFmpeg remains only as a compatibility fallback.

The Studio accepts audio, video, cover art, and BGA by file picker or drag-and-drop. A video with audio can be imported once as both music and BGA; choosing ordinary new audio still clears the previous cover and BGA. The new media filename remains the default title. Song ID may be allocated automatically or supplied manually.

Browser audio playback does not use the source file directly. The runtime creates a **320 kbps MP3 cache** keyed by source path, size, and modification time. The same cached file is reused as the final `track.mp3`, avoiding a second transcode.

BGA preview does not transcode the full video. Bundled FFmpeg extracts a static JPEG preview frame while the original MP4 remains unchanged and is written as `pv.mp4` when the chart is published.

MiaCode and MajdataViewX are optional independent preview tools:

```text
tools/MiaCode-v1.0.0-win64/MiaCode.exe
tools/MajdataViewX-v6.2.0/MajdataEdit-Neo.exe
```

Running jobs can be cancelled. Incomplete charts are not published. Final files are written only after complete CUDA Harness ACCEPT, a bound permit, and an identity-preserving Simai round trip.