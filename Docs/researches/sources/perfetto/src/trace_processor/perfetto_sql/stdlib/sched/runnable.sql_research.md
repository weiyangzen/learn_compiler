# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/runnable.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/runnable.sql`
- Purpose: map each `Running` `thread_state` to prior runnable states. Key table `sched_previous_runnable_on_thread` uses windowed `max(id)` over per-`utid` ordered states, distinguishing any runnable vs runnable with valid non-IRQ waker. Integration: helper for latency/wakeup analyses. Risks/study notes: relies on `id` order being chronology within a thread and drops `dur = -1` rows.
