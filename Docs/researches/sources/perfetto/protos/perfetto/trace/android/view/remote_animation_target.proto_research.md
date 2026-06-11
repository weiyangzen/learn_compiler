# Research: sources/perfetto/protos/perfetto/trace/android/view/remote_animation_target.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/remote_animation_target.proto`
Purpose: proto representation of `RemoteAnimationTarget`. Key symbols: task/mode, leash/start leash, translucency, multiple bounds rects, source position, nested `WindowConfigurationProto`. Dependencies: imports window configuration, point, rect, and surface control protos. Integration role: nested in remote animation adapters for shell/WM animation tracing. Risks/study: several bounds fields are easy to confuse; comments distinguish source position from leash transform.
