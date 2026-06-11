# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle.sql`
Purpose: turns CPU idle-state counters into intervals.

Important symbols/configuration: `cpu_idle_counters` uses `counter_leading_intervals!` over `cpuidle` tracks; converts sentinel `4294967295` to `-1` for active state.

Dependencies: `counters.intervals`, `counter`, `cpu_counter_track`.

Integration role: basis for idle-state summaries and percentages.

Risks/study notes: active-state encoding is trace-format-specific; comments mention null/undefined states but query only casts values and does not add extra validation.
