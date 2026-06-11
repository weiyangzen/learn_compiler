# Research: sources/perfetto/protos/perfetto/trace/track_event/debug_annotation.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/debug_annotation.proto`
Purpose: generic nested key/value annotation system for TrackEvents. Important symbols: `DebugAnnotation`, interned/non-interned names and strings, typed scalar values, `proto_value`, repeated `dict_entries`/`array_values`, and deprecated `NestedValue`; plus interned helper messages. Integration role: used in TrackEvents, tests, and extension payloads. Risks/study: comments explicitly mark this as unstable debug data rather than a stable metrics surface; nested encoding rules matter for consumers.
