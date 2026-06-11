# Research: sources/perfetto/protos/perfetto/trace/android/server/windowcontainerthumbnail.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/server/windowcontainerthumbnail.proto`
Purpose: thumbnail object snapshot for window containers. Key symbols: width/height plus nested `SurfaceAnimatorProto`. Dependencies: imports surface animator proto. Integration role: optional nested field in activity/window manager traces. Risks/study: no pixel content, only metadata and animation wrapper.
