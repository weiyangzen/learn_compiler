# Research: sources/perfetto/src/trace_processor/importers/perf/perf_counter.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_counter.cc`
Purpose: implements a small adapter from perf counter values to rows in Perfetto’s counter table. Important symbols: `AddDelta` accumulates onto `last_count_`, and `AddCount` enforces monotonicity with `PERFETTO_CHECK`. Dependencies/integration: created by `PerfEventAttr` and backed by `tables::CounterTable`. Risks/study notes: decreasing/resetting counters are not tolerated in `AddCount`, and accumulation uses `double`, so precision loss is possible for very large counts.
