# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/thread.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/thread.sql`
Purpose: thread-level utilization and cycle summaries.

Important symbols/configuration: `cpu_thread_utilization_per_period/per_second` filter `sched` by `utid`; `cpu_cycles_per_thread` aggregates from `cpu_cycles_per_thread_per_cpu`; interval functions mirror process/system formulas; `cpu_thread_utilization_in_interval` returns both thread and owning process identifiers.

Dependencies: general/thread_cpu modules, `time.conversion`, `intervals.intersect`, `thread`.

Integration role: thread-facing public API.

Risks/study notes: same slow-window caveat; comments label `upid` as “Unique process id” in output but primary grouping is still per `utid`.
