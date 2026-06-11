# Research: sources/perfetto/protos/perfetto/trace/trace_packet_defaults.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/trace_packet_defaults.proto`
Purpose: defines per-sequence default values mirroring selected `TracePacket` fields. Important symbols: `TracePacketDefaults`, default `timestamp_clock_id`, `TrackEventDefaults`, `PerfSampleDefaults`, `V8CodeDefaults`. Dependencies: imports `v8.proto`, `profile_packet.proto`, `track_event.proto`. Integration role: consumed together with `TracePacket.sequence_flags`/incremental-state handling. Risks/study: field IDs intentionally match `TracePacket`; readers must apply these defaults sequence-locally, not globally.
