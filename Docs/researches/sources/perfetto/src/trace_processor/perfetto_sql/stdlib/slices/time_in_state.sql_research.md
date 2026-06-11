# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/time_in_state.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/time_in_state.sql`
- Purpose: per-thread-slice scheduler-state breakdown. Table `thread_slice_time_in_state` intersects `thread_slice` with `thread_state`, grouping by `(slice, state, io_wait, blocked_function)`. Integration: slice-centric wrapper over scheduler data. Risk: requires scheduling data and finite durations.
