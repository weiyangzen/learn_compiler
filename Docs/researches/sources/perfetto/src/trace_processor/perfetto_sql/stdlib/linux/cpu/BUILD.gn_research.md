# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/BUILD.gn`
Purpose: GN manifest for Linux CPU utilities.

Important symbols/configuration: exports frequency/idle/idle_stats/idle_time_in_state; depends on `utilization`.

Dependencies: `perfetto_sql.gni`, `utilization` module.

Integration role: groups CPU-specific metrics under one package.

Risks/study notes: no issues beyond dependency layering.
