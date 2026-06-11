# Research: sources/perfetto/protos/perfetto/trace/trigger.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/trigger.proto`
Purpose: records which trigger fired a tracing session and related provenance. Important symbols: `trigger_name`, `producer_name`, `trusted_producer_uid`, `stop_delay_ms`. Integration role: `TracePacket.trigger` and also `clone_snapshot_trigger`. Risks/study: these fields are trace-control metadata, not event payloads from ordinary producers.
