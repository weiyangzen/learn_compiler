# Research: sources/perfetto/src/trace_processor/importers/common/stats_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/stats_tracker.h`
Defines a context-scoped facade over `GlobalStatsTracker`. Constructor eagerly zero-emits all `kMachineAndTrace` single stats for the current context, and the rest of the API simply forwards set/increment/get operations with `machine_id` and `trace_id` filled in. Integration role is making per-trace/per-machine stats writes concise and consistent. Risk/study note: this header-only wrapper encodes an initialization side effect that callers get merely by construction.
