# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle_stats.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle_stats.sql`
Purpose: aggregate idle-state statistics per CPU core.

Important symbols/configuration: `cpu_idle_stats` groups `cpu_idle_counters` for `idle >= 0`, remaps state to `(idle + 1)`, computes count/sum/avg duration and idle percentage against total per CPU.

Dependencies: `linux.cpu.idle`.

Integration role: simple summary table for C-state residency.

Risks/study notes: total denominator includes active periods from `cpu_idle_counters`, which matches comment intent; state renumbering makes C0 absent here and shifts reported state values.
