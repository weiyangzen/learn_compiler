# Research: sources/perfetto/protos/perfetto/trace/track_event/thread_descriptor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/thread_descriptor.proto`
Purpose: generic thread metadata for thread-scoped tracks. Important symbols: `pid`, `tid`, `thread_name`, deprecated Chrome thread type and reference-timestamp/counter fields, plus `legacy_sort_index`. Integration role: embedded in `TrackDescriptor.thread`; older `TracePacket.thread_descriptor` is deprecated. Risks/study: legacy timestamp/counter bases remain for compatibility but comments point to `ClockSnapshot` and extra counters as replacements.
