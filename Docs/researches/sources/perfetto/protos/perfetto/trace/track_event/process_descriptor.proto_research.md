# Research: sources/perfetto/protos/perfetto/trace/track_event/process_descriptor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/process_descriptor.proto`
Purpose: generic process metadata for process-scoped tracks. Important symbols: `pid`, `cmdline`, `process_name`, `process_priority`, `start_timestamp_ns`, plus deprecated Chrome-specific fields and `process_labels`. Integration role: embedded in `TrackDescriptor.process`; older `TracePacket.process_descriptor` is deprecated in favor of this. Risks/study: comments separate modern generic fields from legacy compatibility fields; start timestamps are tied to the default trace clock.
