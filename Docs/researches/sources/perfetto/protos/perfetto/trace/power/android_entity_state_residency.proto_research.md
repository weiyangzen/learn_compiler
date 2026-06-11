# Research: sources/perfetto/protos/perfetto/trace/power/android_entity_state_residency.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/power/android_entity_state_residency.proto`
Purpose: records device power-entity states and residency counters from PowerStats HAL style data. Important symbols: `EntityStateResidency`, `PowerEntityState` metadata table, and repeated `StateResidency` samples keyed by `entity_index`/`state_index`. Integration role: `TracePacket.entity_state_residency`. Risks/study: the schema assumes index-based joins between descriptor-like state metadata and later samples; trace readers must handle the “metadata only at trace start” pattern.
