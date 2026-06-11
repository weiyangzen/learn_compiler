# Research: sources/perfetto/ui/src/base/async_guard.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/async_guard.ts`
- Purpose: ensures a given async operation cannot overlap with itself; concurrent callers share one in-flight promise.
- Important symbols/config: `AsyncGuard<T>` with a single `pendingPromise` field and a `run(func)` method that memoizes only while work is active.
- Dependencies/integration: no imports; used as a concurrency primitive by higher-level helpers like `AsyncLazy`.
- Risks/study notes: `func` is assumed to return a promise; if it throws synchronously before returning one, the guard does not wrap that failure explicitly. Rejections are not cached because `pendingPromise` is cleared in `finally()`.
