# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/with_context.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/with_context.sql`
- Purpose: human-friendly `sched_with_thread_process` view joining `sched` to `thread`/`process`. Integration: convenience projection for scheduler consumers that need names without repeating joins. Risk: process join is left-join, so kernel or orphan threads can have null process fields.
