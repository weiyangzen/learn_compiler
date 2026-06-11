# Research: sources/perfetto/protos/perfetto/trace/android/view/insetssourcecontrol.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/insetssourcecontrol.proto`
Purpose: proto form of an `InsetsSourceControl`. Key symbols: position, leash surface control, numeric type, deprecated string type. Dependencies: imports point and surface control protos. Integration role: links insets state to surface handles that animate/control them. Risks/study: leash identity is indirect; matching to other traces requires the `SurfaceControlProto`.
