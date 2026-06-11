# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/partitioned_intervals.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/partitioned_intervals.h`
- Purpose: custom type for partitioned interval storage/intersection support.
- Important symbols: `Partition` with `intervals`, `sql_values`, `is_nonoverlapping`, `last_interval`; `Partitions` hashed by `uint64_t`; `PartitionedTable::kName = "INTERVAL_TREE_PARTITIONS"` and nested `UserData { StringPool* pool; }`.
- Dependencies: `Interval`, `SqlValue`, `interval_intersector.h`, `StringPool`, Perfetto hash map utilities.
- Integration role: backing structure for interval-related intrinsics/macros, preserving partition-column names and optional pooled-string context.
- Risks/study notes: `intervals` and `sql_values` are parallel state; `UserData` is a raw pointer with lifetime managed elsewhere; `is_nonoverlapping` and `last_interval` are optimization hints that become correctness-sensitive if stale.
