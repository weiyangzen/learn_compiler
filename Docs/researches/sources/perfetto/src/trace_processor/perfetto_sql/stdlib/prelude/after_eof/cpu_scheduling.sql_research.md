# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/cpu_scheduling.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/cpu_scheduling.sql`
- Purpose: typed CPU/scheduler surface. Symbols: `cpu`, `cpu_available_frequencies`, `sched`, alias `sched_slice`, and `thread_state`; all wrap intrinsic tables with host/multi-machine-friendly `cpu`/`ucpu` columns. Integration: core scheduling substrate used heavily by `sched/*`, `slices/*`, and viz modules. Risks: some legacy columns remain (`ts_end`); correctness depends on intrinsic scheduling import semantics.
