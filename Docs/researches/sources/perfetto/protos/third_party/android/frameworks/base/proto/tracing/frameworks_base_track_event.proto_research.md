# Research: sources/perfetto/protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_track_event.proto

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_track_event.proto`
- Purpose: adds Android framework-specific typed payloads onto `perfetto.protos.TrackEvent` via `proto2` extensions under package `com.android.internal`.
- Important symbols: many event payload messages (`AndroidMessageQueue`, `AndroidJobSchedulerJob`, `AndroidBroadcastEvent`, `AndroidProcess*`, `AndroidServiceStateChangedEvent`, `AndroidProviderStateChangedEvent`) plus enums mirroring Android runtime/framework states.
- ABI/schema details: `FrameworksBaseTrackEvent` extends `TrackEvent` in the 2004-2016 range, with comments documenting usable IDs, ownership, and next ID. This is the critical compatibility surface.
- Dependencies: `import public "protos/perfetto/trace/track_event/track_event.proto"`; consumers must already understand Perfetto TrackEvent extension decoding.
- Integration role: acts as the Android framework “source-of-truth mirror” for Perfetto typed trace payloads, especially process lifecycle, broadcasts, freezer, binder death, jobs, and bitmap/message queue instrumentation.
- Risks: many fields intentionally use raw `int32`/`int64` instead of enums/bools for compatibility or historical reasons (`mutable_pixels`, bitfields, stop reasons), so downstream decoders must not over-assume semantics. Comments note some fields are only valid in specific states.
- Study notes: field comments frequently encode lifecycle validity constraints and provenance; extension ID `2007` is explicitly reserved for `frameworks/native`, showing cross-repo coordination pressure.
