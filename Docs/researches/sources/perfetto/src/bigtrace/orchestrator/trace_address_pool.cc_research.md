# Research: sources/perfetto/src/bigtrace/orchestrator/trace_address_pool.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/trace_address_pool.cc`
- Purpose: thread-safe pool of remaining trace addresses for a query, with support for requeueing cancelled work.
- Important symbols/config: `Pop()` removes from the back and increments `running_queries_`; `MarkCancelled()` decrements running count and requeues the trace; `RemainingCount()` sums queued plus in-flight work.
- Dependencies/integration: used by orchestrator worker threads to distribute traces and preserve unfinished work during cancellation/preemption.
- Risks/study notes: there is no non-cancel completion path decrementing `running_queries_` in this file, so the visible design relies on overall query lifecycle rather than exact in-flight accounting. That makes `RemainingCount()` semantics worth tracing carefully against orchestrator logic.
