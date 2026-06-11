# Research: sources/perfetto/protos/perfetto/trace/android/view/insetsstate.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/insetsstate.proto`
Purpose: whole `InsetsState` snapshot. Key symbols: repeated `InsetsSourceProto`, display frame, display cutout. Dependencies: imports rect, display cutout, and insets source protos. Integration role: shared by view-side and WM-side insets state controllers. Risks/study: ordering of `sources` is not semantically documented here; type number inside each source is the real key.
