# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/tables.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/tables.sql`
- Purpose: declares mutable table `_trace_metrics(name STRING)`. Integration: later wrapped by `trace_metrics`; parser/runtime evidently populate it elsewhere. Risk: no logic here, but consumers should treat it as engine-managed state, not user data.
