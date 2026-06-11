# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/time_in_state.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/time_in_state.sql`
- Purpose: aggregate time-in-state by thread, interval, and CPU. Symbols: `sched_time_in_state_for_thread`, `_case_for_state`, `sched_percentage_of_time_in_state`, interval-scoped functions for thread and CPU. Integration: reusable scheduler-summary layer used directly or by slice modules. Risks/study notes: interval functions are explicitly slow for many intervals; percentages are integer-truncated.
