# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/states.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/states.sql`
- Purpose: state-name pretty-printers. Symbols: `sched_state_to_human_readable_string` and `sched_state_io_to_human_readable_string`. Integration: presentation helper for scheduler analytics/UI. Risk: mapping is static and intentionally incomplete for niche/complex states.
