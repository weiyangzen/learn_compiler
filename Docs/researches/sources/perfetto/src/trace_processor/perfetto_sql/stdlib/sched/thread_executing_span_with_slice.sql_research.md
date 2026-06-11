# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_executing_span_with_slice.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_executing_span_with_slice.sql`
- Purpose: enrich critical-path spans with thread-state and slice stacks, then emit stack or pprof views. Key symbols: `_critical_path_all`, `_span_thread_state_slice`, `_critical_path_stack`, `_thread_executing_span_critical_path_stack`, `_critical_path_graph`; deps on `slices.flat_slices`, `sched.thread_executing_span`, `intervals.intersect`. Integration: debugging/viz layer for causal scheduling analysis. Risks: many materialized/span-join cross products can be expensive; slice names are deferred intentionally to reduce blow-up.
