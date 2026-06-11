# Research: sources/perfetto/protos/third_party/android/frameworks/base/proto/tracing/BUILD.gn

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/android/frameworks/base/proto/tracing/BUILD.gn`
- Purpose: defines a generated Perfetto proto target for Android `frameworks/base` TrackEvent extensions.
- Key config: imports `proto_library.gni`; target name is parameterized as `frameworks_base_track_event_@TYPE@`, so the same GN template likely emits multiple backend variants.
- Inputs/deps: compiles only `frameworks_base_track_event.proto`; `public_deps` exposes the core TrackEvent proto target at `perfetto/trace/track_event:@TYPE@`.
- Integration role: this is the build-system bridge that makes the Android framework extension schema consumable anywhere the base TrackEvent schema is already linked.
- Risks: the `@TYPE@` substitution and relative path depth are brittle; incorrect target naming or moved directories will break generation rather than runtime.
- Study note: compare with the parallel `frameworks/native` BUILD to see the split between Android framework-owned and native-owned extension ID ranges.
