# Research: sources/perfetto/src/trace_processor/importers/perf/perf_counter.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_counter.h`
Purpose: declares the perf-counter helper and preserves whether the underlying event is treated as a “timebase.” Important symbols: constructor, `is_timebase()`, `AddDelta`, `AddCount`, `last_count_`. Dependencies/integration: used per event and optionally per CPU by `PerfEventAttr`. Risks/study notes: state is mutable and local to the instance, so caller partitioning by CPU/session has to be correct for counts to remain meaningful.
