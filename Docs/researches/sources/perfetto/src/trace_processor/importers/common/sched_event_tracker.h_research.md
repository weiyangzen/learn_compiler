# Research: sources/perfetto/src/trace_processor/importers/common/sched_event_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/sched_event_tracker.h`
Defines an inline helper for writing and closing `sched_slice` rows. Core methods are `AddStartSlice`, `ClosePendingSlice`, `GetEndTimestampForPendingSlice`, and `SetEndStateForPendingSlice`; it depends on `CpuTracker` for machine-global CPU IDs and writes directly to `SchedSliceTable`. Integration role is low-overhead sched slice mutation on parser hot paths. Risk is that callers manipulate raw row numbers, so stale indices or double-closes would be easy to misuse.
