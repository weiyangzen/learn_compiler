# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/views.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/views.sql`
- Purpose: exposes `perf_sample` over `__intrinsic_perf_sample`. Integration: minimal prelude needed before richer profiling modules; later `stacks.cpu_profiling` unions this with other profilers. Risk: thin wrapper only; sampling semantics and unwind errors come from intrinsic import.
