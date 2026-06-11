# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_state_flattened.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_state_flattened.sql`
- Purpose: join flattened slices with `thread_state` and provide raw/aggregated per-slice state breakdowns. Symbols: `__span_joined_thread`, `_get_flattened_thread_state`, `_get_flattened_thread_state_aggregated`; deps on `slices.flat_slices`. Integration: bridges slice-centric and scheduler-centric analysis. Risks: functions assume a single “interesting” slice/track selection and use span joins, so broad queries can be costly.
