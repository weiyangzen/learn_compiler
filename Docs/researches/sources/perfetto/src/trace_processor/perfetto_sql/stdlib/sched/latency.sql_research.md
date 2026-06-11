# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/latency.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/latency.sql`
- Purpose: compute runnable latency for each running interval. Symbols: `_sched_with_thread_state_join` matches `sched` to `thread_state` on `(utid, ts, dur)`; `sched_latency_for_running_interval` joins to `sched_previous_runnable_on_thread`. Integration: scheduler latency metric layer on top of prelude + `sched.runnable`. Risk: exact timestamp/duration equality between `sched` and `thread_state` is assumed.
