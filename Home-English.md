# maimai Chart Studio Wiki

English Home | [中文首页](Home)

The current public release is **1.1.0**. The project generates maimai DX Simai charts from music audio, BPM, game version, and target difficulty constants. The generator proposes charts while the CUDA Harness validates candidates and complete charts; publication requires a complete permit and an identity-preserving Simai round trip.

Highlights in 1.1.0:

- BASIC / ADVANCED use lightweight V4 combined sampling; EXPERT / MASTER / Re:MASTER use joint WHAT + relational WHERE.
- `no allowed factor ids` enters bounded resume sampling instead of terminating the job.
- Automatic song IDs use a cross-process lock so concurrent Studio instances cannot allocate the same ID.
- Choosing new audio clears the previous cover/BGA; fixed-size asset drop zones support local import, clear, and preview.
- BGA preview uses a static FFmpeg frame. A video with audio can be imported once as both music and BGA, then published as a true 320 kbps `track.mp3` plus video-only `pv.mp4`.
- Audio preview uses a normalized 320 kbps MP3 cache; final `track.mp3` reuses the same cache without a second transcode.
- FFmpeg is bundled with the release; MiaCode and MajdataViewX remain separate external preview actions.
- WHEN applies boundary calibration for anomalously empty opening bars and genuine end fades while leaving interior sections model-driven.
- MaiMuriDX same-pad Hold/Tap/Touch overlap boundaries are masked during candidate sampling; resume freezes validated prefixes and reuses cached context instead of re-forwarding most of a chart.

## Navigation

- [Setup and operation](Setup-and-operation)
- [Architecture and workflow](Architecture-and-workflow)
- [Limits and troubleshooting](Limits-and-troubleshooting)
- [中文首页](Home)

Original source is Apache-2.0. MERT model material is CC BY-NC 4.0, so distributions containing the weights are restricted to non-commercial use.