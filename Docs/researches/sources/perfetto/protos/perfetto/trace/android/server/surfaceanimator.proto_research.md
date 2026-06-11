# Research: sources/perfetto/protos/perfetto/trace/android/server/surfaceanimator.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/server/surfaceanimator.proto`
Purpose: snapshot of `SurfaceAnimator`. Key symbols: `SurfaceAnimatorProto` with `leash`, `animation_start_delayed`, and nested `AnimationAdapterProto`. Dependencies: imports animation adapter and surface control protos. Integration role: nested inside multiple WM/server objects needing animation state. Risks/study: compact wrapper, but semantics depend heavily on imported submessages.
