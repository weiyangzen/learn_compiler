# Research: sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrackEventBuilder.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrackEventBuilder.java`
Fluent builder for event extras, tracks, counters, flows, and proto payloads. Key mechanisms are thread-local root builder reuse, `Pool`/`RingBuffer` caches, optional debug-mode structural checks, and child builders for nested proto scopes. Integration role: fast-path object reuse above JNI/native structs to minimize per-event allocations. Risks: caches key by `String.hashCode()` and then verify equality, debug checks are disabled unless requested, and object lifetime relies on `mPendingPointers` retaining Java wrappers until emit.
