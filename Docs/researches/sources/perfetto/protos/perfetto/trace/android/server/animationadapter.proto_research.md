# Research: sources/perfetto/protos/perfetto/trace/android/server/animationadapter.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/server/animationadapter.proto`
Purpose: WM animation adapter/object graph snapshot. Key symbols: `AnimationAdapterProto`, local vs remote wrappers, spec variants (`Window`, `Move`, `Alpha`, `Rotation`), and `duration_ms` values as JS strings. Dependencies: imports `graphics/point.proto` and `view/remote_animation_target.proto`. Integration role: nested within WM/server animation-related dumps. Risks/study: `oneof` is not used for spec variants, so multiple spec submessages could technically coexist even if runtime model expects one.
