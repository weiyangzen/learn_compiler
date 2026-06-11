# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_drain_in_watts.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_drain_in_watts.sql`
Defines a static mapping from power counter names to subsystems and derives per-sample average power drain (`drain_w`) from cumulative energy counters. Important objects are `power_counters` and `drain_in_watts`, using `LEAD` over each `track_id` and basic overflow handling. Integration role is generic power-counter normalization; risks/study notes: overflow handling intentionally underestimates drain between wrap points, and the subsystem mapping is name-based and incomplete by construction.
