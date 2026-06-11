# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/system.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/system.sql`
Purpose: system-wide CPU utilization and cycle aggregates.

Important symbols/configuration: `cpu_utilization_per_period` and `cpu_utilization_per_second` compute normalized and unnormalized runtime over non-idle sched spans; `cpu_cycles`, `cpu_cycles_in_interval`, `cpu_utilization_in_interval`, `cpu_cycles_per_cpu`, and `cpu_cycles_per_cpu_in_interval` aggregate over `_cpu_freq_per_thread`.

Dependencies: general/thread_cpu modules, `time.conversion`, `intervals.intersect`, `cpu`, `thread`.

Integration role: top-level system metrics analogous to `/proc/stat`-style summaries.

Risks/study notes: same performance caveat for interval functions; normalized utilization divides by `SELECT max(cpu)+1 FROM cpu`, so sparse CPU numbering would distort percentages if present.
