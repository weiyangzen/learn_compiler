# Research: sources/perfetto/src/trace_processor/importers/etm/target_memory_reader.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/target_memory_reader.h`
Purpose: declaration of the target-memory callback adapter. Public surface is `ReadTargetMemory`, cache invalidation, `SetTs`, `SetPeContext`, and `FindMapping`.
Integration: OpenCSD-facing memory service. Risks/study notes: this snapshot shows duplicated `address_range.h` includes and uninitialized `ts_`/`cached_mapping_` members, which is a real UB risk unless callers always initialize state before any read.
