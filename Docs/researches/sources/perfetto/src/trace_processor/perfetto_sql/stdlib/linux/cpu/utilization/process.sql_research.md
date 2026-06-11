# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/process.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/process.sql`
Purpose: process-level CPU utilization and cycle summaries, both trace-wide and interval-limited.

Important symbols/configuration: `cpu_process_utilization_per_period/per_second` filter `sched` by `upid`; `cpu_cycles_per_process` aggregates from `cpu_cycles_per_thread_per_cpu`; interval functions intersect `_cpu_freq_per_thread` with a literal window and compute runtime, awake runtime, cycle sums, min/max/avg frequency; `cpu_process_utilization_in_interval` converts awake runtime to normalized and unnormalized percentages.

Dependencies: `linux.cpu.utilization.general`, `thread_cpu`, `time.conversion`, `intervals.intersect`, `thread`, `process`.

Integration role: public process-facing API over the lower-level thread/CPU frequency join.

Risks/study notes: comments warn interval functions are slow for many windows; awake-time math uses `to_monotonic`, so results intentionally exclude suspend time; average frequency formulas ignore null-freq durations only partially.
