# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/trace_bounds.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/trace_bounds.sql`
- Purpose: defines `_trace_bounds` storage and convenience functions `trace_start()`, `trace_end()`, `trace_dur()`. Integration: foundational time-bound helpers used broadly, including camera DMA span logic. Risk: `_trace_bounds` initial value is `0/0` until runtime population, so premature reads would be meaningless.
