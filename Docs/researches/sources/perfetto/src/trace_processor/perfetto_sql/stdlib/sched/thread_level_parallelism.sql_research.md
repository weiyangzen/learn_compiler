# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_level_parallelism.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_level_parallelism.sql`
- Purpose: timeline counters for runnable threads, uninterruptible sleepers, and active CPUs. Symbols: `sched_runnable_thread_count`, `sched_uninterruptible_sleep_thread_count`, `sched_active_cpu_count`, all using `intervals_overlap_count!`. Integration: coarse-grained scheduling pressure metrics. Risk: active CPU count excludes idle threads by joining `thread.is_idle`; accuracy depends on idle-thread identification.
