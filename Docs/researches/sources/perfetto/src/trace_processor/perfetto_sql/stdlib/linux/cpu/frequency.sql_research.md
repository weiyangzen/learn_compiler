# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/frequency.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/frequency.sql`
Purpose: turns CPU frequency counters into constant-value intervals.

Important symbols/configuration: `cpu_frequency_counters` uses `counter_leading_intervals!` over `counter` joined to `cpu_counter_track.name = 'cpufreq'`, casts `value` to `freq`, and joins through `cpu_counter_track` to `cpu` to expose both `ucpu` and logical `cpu`.

Dependencies: `counters.intervals`, `counter`, `cpu_counter_track`, `cpu`.

Integration role: base table for later cycle/utilization computations.

Risks/study notes: requires matching machine/cpu join; missing frequency data propagates as nulls into downstream cycle estimates.
