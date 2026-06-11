# Research: sources/perfetto/protos/perfetto/trace/trace_uuid.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/trace_uuid.proto`
Purpose: standalone trace UUID packet. Important symbols: `TraceUuid.msb` and `lsb`. Integration role: `TracePacket.trace_uuid`, decoupling persisted-trace identity from session config identity. Risks/study: comments note snapshot use-cases where trace UUID diverges from `TraceConfig` UUID fields.
