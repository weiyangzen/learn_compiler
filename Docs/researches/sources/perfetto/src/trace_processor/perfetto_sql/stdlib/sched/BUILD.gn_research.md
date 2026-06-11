# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/BUILD.gn`
- Registers scheduling-analysis modules (`latency.sql`, `runnable.sql`, `states.sql`, `thread_executing_span*.sql`, `thread_level_parallelism.sql`, `thread_state_flattened.sql`, `time_in_state.sql`, `with_context.sql`). Integration: one build bundle for higher-level scheduler analysis. Risk: omissions here hide otherwise valid SQL modules.
