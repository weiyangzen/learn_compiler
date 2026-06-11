# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle_time_in_state.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle_time_in_state.sql`
Purpose: compute per-state incremental residency percentages from sysfs cpuidle counters.

Important symbols/configuration: `linux_per_cpu_idle_time_in_state_counters` extracts `cpu_idle_state` tracks, computes deltas with `lag`, converts elapsed ns to us via `time_to_us`, caps percentage at 100, and synthesizes `C0` by subtracting other states from total time slice. `linux_cpu_idle_time_in_state_counters` aggregates across CPUs.

Dependencies: `time.conversion`, `counter`, `track`, `extract_arg`.

Integration role: complements event-based idle tables with sysfs counter-based residency.

Risks/study notes: `cpu_counts_per_machine` is defined but unused; negative/over-100 artifacts are clamped only in final percentage/C0 formulas; assumes monotonic counters.
