# Research: sources/perfetto/protos/third_party/android/frameworks/native/tracing/BUILD.gn

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/android/frameworks/native/tracing/BUILD.gn`
- Purpose: build target for Android `frameworks/native` TrackEvent extensions.
- Key config: uses the same `perfetto_proto_library` GN template pattern as the framework/base target, with `frameworks_native_track_event_@TYPE@`.
- Inputs/deps: compiles `frameworks_native_track_event.proto`; exports a public dependency on core TrackEvent.
- Integration role: isolates native-platform trace extensions into a separate target and namespace while still plugging into the same Perfetto TrackEvent extension mechanism.
- Risks: same path and substitution fragility as the `frameworks/base` rule; consumers must link both targets if they need both extension families.
- Study note: the split is reflected both in GN and in extension-number ownership comments inside the proto.
