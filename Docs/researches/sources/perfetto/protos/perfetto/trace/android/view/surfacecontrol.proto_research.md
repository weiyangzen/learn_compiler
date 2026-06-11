# Research: sources/perfetto/protos/perfetto/trace/android/view/surfacecontrol.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/surfacecontrol.proto`
Purpose: lightweight `SurfaceControl` identity snapshot. Key symbols: `hash_code`, `name`, `layerId`. Dependencies: self-contained. Integration role: used throughout WM/animation/insets protos to connect logical objects to surface-layer identities. Risks/study: field naming uses `layerId` camel case unlike most schema; identity stability depends on producer behavior.
