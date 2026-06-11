# Research: sources/perfetto/protos/perfetto/trace/profiling/smaps.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/smaps.proto`
Purpose: records process memory maps either entry-by-entry or in packed structure-of-arrays form. Important symbols: `SmapsEntry`, `PackedSmaps`, `SmapsPacket`. Integration role: `TracePacket.smaps_packet`. Risks/study: `PackedSmaps` requires all repeated packed arrays to have identical logical lengths; `name_id` vs `aggregate_count` semantics depend on collection mode.
