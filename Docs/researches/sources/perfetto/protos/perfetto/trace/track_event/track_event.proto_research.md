# Research: sources/perfetto/protos/perfetto/trace/track_event/track_event.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/track_event.proto`
Purpose: stable public schema for trace events on tracks, plus many Chrome/Android typed arguments and legacy compatibility fields. Important symbols: `TrackEvent` categories/name interning, `Type`, `track_uuid`, counter value fields, extra counters, flow IDs, correlation IDs, inline or interned `Callstack`, `debug_annotations`, typed argument fields, extension range `1000..10000`, legacy timestamp/thread-time/instruction-count encodings, `TrackEventDefaults`, `EventCategory`, `EventName`. Dependencies: imports debug/log/task/chrome/screenshot/source-location schemas. Integration role: primary producer-facing instrumentation ABI and central payload in `TracePacket.track_event`. Risks/study: stable API stops before the typed Chrome/Android fields; flow/correlation/callstack semantics are rich, while legacy fields remain for back-compat only.
