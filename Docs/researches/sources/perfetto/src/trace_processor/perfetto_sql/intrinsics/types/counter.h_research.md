# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/counter.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/counter.h`
- Purpose: in-memory partitioned representation of counter tracks.
- Important symbols: `CounterTrackPartition` stores parallel `id/ts/val` vectors plus `last_equal_*` state; `PartitionedCounter` exposes `kName = "COUNTER_TRACK_PARTITIONS"` and a hashed map keyed by `int64_t`.
- Dependencies: Perfetto `FlatHashMap` and `AlreadyHashed`.
- Integration role: likely passed through intrinsic functions that compute counter-derived intervals/windows.
- Risks/study notes: parallel vectors require strict size/ordering invariants externally; `last_equal_*` fields are uninitialized unless producer code sets them, so construction discipline matters.
