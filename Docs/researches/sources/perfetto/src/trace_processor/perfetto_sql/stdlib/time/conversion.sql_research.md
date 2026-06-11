# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/time/conversion.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/time/conversion.sql`
- Purpose: simple unit conversion helpers between ns/us/ms/s/min/hours/days. Symbols: `time_from_*` and `time_to_*` functions, all direct arithmetic. Integration: convenience layer for SQL authors to avoid magic constants. Risk: integer arithmetic only; return types vary (`TIMESTAMP` vs `LONG`) but all represent nanosecond counts.
