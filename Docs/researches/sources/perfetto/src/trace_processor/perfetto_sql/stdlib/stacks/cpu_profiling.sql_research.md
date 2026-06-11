# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/cpu_profiling.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/cpu_profiling.sql`
- Purpose: unify CPU profiling samples and summarize callstack trees. Symbols: `cpu_profiling_samples` unions `perf_sample`, `instruments_sample`, and `cpu_profile_stack_sample`; `_cpu_profiling_self_callsites`; `cpu_profiling_summary_tree` uses callstack helper macros from `callstacks.stack_profile`. Integration: common profiling view across multiple profilers. Risks: sample IDs are synthetic row numbers; data completeness depends on available `callsite_id`/`utid`/`ucpu`.
