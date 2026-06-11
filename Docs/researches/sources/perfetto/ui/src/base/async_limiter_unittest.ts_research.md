# Research: sources/perfetto/ui/src/base/async_limiter_unittest.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/async_limiter_unittest.ts`
- Purpose: covers execution ordering, overwrite behavior, error propagation, and recovery for `AsyncLimiter`.
- Important symbols/config: tests named `no concurrent callbacks`, `queueing`, `multiple queuing`, `error in callback bubbles up to caller`, and `chain continues even when one callback fails`.
- Dependencies/integration: uses `vi.fn()` mocks, so the project test environment is Vitest-compatible.
- Risks/study notes: concurrency assertions are lightweight because mocked callbacks are synchronous; still, the suite documents the intended “drop intermediate queued task” contract clearly.
