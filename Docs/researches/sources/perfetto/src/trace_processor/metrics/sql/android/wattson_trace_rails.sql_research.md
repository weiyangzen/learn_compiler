# Research: sources/perfetto/src/trace_processor/metrics/sql/android/wattson_trace_rails.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/wattson_trace_rails.sql`
- Purpose: whole-trace Wattson subsystem energy metric.
- Important symbols: `_wattson_period_windows` uses `trace_start()`/`trace_dur()` with single `period_id = 1`; runs `android/wattson_rail_relations.sql`.
- Dependencies/integration: simplest rail wrapper; output format matches other Wattson time-period metrics.
- Risks/study notes: no per-phase segmentation; all power is flattened over entire trace duration.
