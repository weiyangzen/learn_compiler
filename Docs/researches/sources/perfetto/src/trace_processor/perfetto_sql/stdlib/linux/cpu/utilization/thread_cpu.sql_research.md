# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/thread_cpu.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/thread_cpu.sql`
Purpose: lowest-level thread-per-CPU cycle accounting.

Important symbols/configuration: `cpu_cycles_per_thread_per_cpu` aggregates `_cpu_freq_per_thread` by `(utid, ucpu)` and computes runtime/frequency stats; interval version intersects a literal window first.

Dependencies: `linux.cpu.utilization.general`, `intervals.intersect`, `cpu`.

Integration role: shared fact table for system/thread/process rollups.

Risks/study notes: accuracy requires both sched and `power/cpu_frequency` events; average frequency formula divides by runtime and ignores null-frequency spans only in interval version, not base table.
