# Research: sources/perfetto/src/trace_processor/importers/common/track_tracker.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/track_tracker.cc`
Purpose: concrete track creation path for blueprint-based tracks. `AddTrack` materializes a `tables::TrackTable::Row`, maps well-known dimensions (`cpu`, `utid`, `upid`) into typed columns, interns dimension arg sets, and optionally emits description/custom args through `ArgsTracker`.
Dependencies: `TraceStorage`, `GlobalArgsTracker`, `CpuTracker`, `ArgsTracker`, and blueprint metadata from `tracks_internal.h`. Risks/study notes: dimension names are string-matched at runtime, so schema spelling is part of the ABI; only integer-typed `cpu/utid/upid` dimensions get promoted, everything else stays in arg sets.
