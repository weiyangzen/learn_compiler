# Research: sources/perfetto/src/bigtrace/orchestrator/resizable_task_pool.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/resizable_task_pool.cc`
- Purpose: manages a per-query set of worker threads that can be resized upward/downward.
- Important symbols/config: `Resize()` cancels and joins excess threads or constructs new `ThreadWithContext` instances; `JoinAll()` joins all remaining threads.
- Dependencies/integration: relies on `ThreadWithContext` from the header and the orchestrator’s cancellation strategy.
- Risks/study notes: shrink path assumes `Cancel()` is safe and sufficient for thread exit. No destructor is shown, so callers must explicitly `JoinAll()` to avoid leaking joinable threads.
