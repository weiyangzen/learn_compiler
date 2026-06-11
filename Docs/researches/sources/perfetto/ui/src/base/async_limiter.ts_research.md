# Research: sources/perfetto/ui/src/base/async_limiter.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/async_limiter.ts`
- Purpose: serial async task runner with a max-depth-1 “latest wins” queue.
- Important symbols/config: `Task` pairs a `Deferred<void>` with `work`; `schedule()` enqueues and starts processing; `runTaskQueue()` resolves skipped tasks immediately whenever newer work supersedes them.
- Dependencies/integration: depends on `Deferred`/`defer` from `deferred`; suitable for UI refresh/backpressure cases where intermediate work can be dropped.
- Risks/study notes: skipped tasks resolve successfully, so callers cannot distinguish “executed” from “discarded” by return value alone; the queue stores only closures and deferreds, with no cancellation tokens or result payloads.
