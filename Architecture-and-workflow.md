# Architecture and workflow

Version 1.1.0 makes the WHEN → WHAT → WHERE split explicit and uses a two-tier difficulty policy. BASIC / ADVANCED use lightweight V4 combined sampling; EXPERT / MASTER / Re:MASTER use the joint WHAT planner followed by relational WHERE. Both paths share the contextual V4 renderer and CUDA Harness.

```mermaid
flowchart TD
    A[Source audio] --> F[log-mel + MERT + bar structure]
    F --> W[WHEN: density budget and anchors]
    W --> T{Difficulty tier}
    T -- BASIC / ADVANCED --> L[Lightweight V4 combined sampling]
    T -- EXPERT / MASTER / Re:MASTER --> J[joint WHAT]
    J --> R[relational WHERE]
    L --> C[CUDA IR candidates]
    R --> C
    C --> H[CUDA Harness]
    H --> Q{Complete ACCEPT?}
    Q -- No --> X[Local recovery / bounded resume]
    X --> T
    Q -- Yes --> P[Simai round-trip identity → publish]
```

WHEN uses local audio activity only at song boundaries. If the opening bar is similarly active to nearby bars but receives anomalously low planner density, a soft continuity correction is applied. At the end, density is reduced only when a sustained genuine fade is detected. Interior bars remain model-driven rather than loudness-driven.

WHAT decides event families and configurations; WHERE decides lanes, Touch regions, Slide routes, and geometry. Legality signals should not suppress an event family merely because another family is safer; the Harness rejects illegal realizations rather than rewarding specific aesthetic patterns.

If candidate sampling reaches `no allowed factor ids`, the job enters bounded resume sampling instead of terminating. Each outer resume starts a fresh per-tick candidate episode while the difficulty-session total candidate budget keeps accumulating, so a saturated hotspot cannot poison later recovery and the search remains globally bounded. Repeated failures return to the nearest causal decision layer. Resume no longer applies a bidirectional relation closure that thaws already-validated sources, so safe prefixes and cached model context can actually be reused.

MaiMuriDX same-pad Hold/Tap/Touch `Overlap` is HARD at the two-frame 180 Hz boundary (33.33 ms), and the same rule is exposed to candidate masks so invalid stacks are rejected during WHERE/sampling rather than after a full-chart pass.

The media pipeline is separate from model conditioning. Original audio remains the source for BPM, MERT, and generation. Studio playback uses a normalized 320 kbps MP3 cache, and publication reuses the same file as `track.mp3`. BGA preview extracts only a static frame. A video with audio can be one shared music/BGA source; publication writes its audio as normalized 320 kbps `track.mp3` and remuxes only the video stream into `pv.mp4` without video re-encoding.

Publication authority remains the complete CUDA Harness: the chart must receive ACCEPT, the permit must bind to the same content digest, and parsing the written Simai must reproduce that digest before files are published.