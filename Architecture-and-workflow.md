# Architecture and workflow

The runtime has two responsibility boundaries: the model/generator and the CUDA Harness. The generator reads music features and chart context to propose events; the Harness applies one CUDA IR and rule implementation to candidates and complete charts.

HARD findings are never silently weakened. The first recovery edits local causal owners. A repeated stop at the same tick expands surrounding context and releases the fixed intent. Earlier safe prefixes and encoded audio context remain cached.

Star timing is selected by music anchors and the joint planning model. Completion and recovery must still satisfy Star bounds, HARD rules, available quality calibration, and the final identity-preserving Simai round trip.

```mermaid
flowchart TD
    A[Audio] --> B[log-mel + MERT + bar structure]
    B --> W[WHEN: density budget → note anchor ticks → Star candidate times]
    W --> T[WHAT: Rest / Tap / Hold / Slide / Touch → durations and modifiers]
    T --> L[WHERE: lanes / Touch sensors → Slide route and geometry]
    L --> C[Encode CUDA IR candidates]
    C --> H[CUDA Harness: HARD + quality + Star bounds + complete coverage]
    H --> Q{Accepted?}
    Q -- Yes --> P[Write Simai → verify parsed digest → publish]
    Q -- Star deficit --> W
    Q -- Infeasible family --> T
    Q -- Lane or route conflict --> L
    Q -- Same tick fails again --> E[Expand causal context and release fixed intent]
    E --> T
```

Feedback returns to the nearest decision layer that caused the issue instead of restarting the full song. Only Star-count feedback returns to WHEN. Ordinary HARD conflicts retry WHERE first; repeated failure at the same tick permits a new WHAT decision.

Dynamic hand capacity is a project HARD rule. Before candidate generation, Hold, Slide, Tap, and Touch occupancy are combined. When both hands are occupied, only Touches covered by the active Slide hand remain eligible. Other established HARD rules are likewise applied as early masks where possible; SOFT only lowers candidate priority and does not inherit MaiMuriDX's raw taxonomy.
