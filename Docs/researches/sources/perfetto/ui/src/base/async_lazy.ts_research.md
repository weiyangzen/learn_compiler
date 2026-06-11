# Research: sources/perfetto/ui/src/base/async_lazy.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/async_lazy.ts`
- Purpose: lazy async initializer with success caching and explicit reset semantics.
- Important symbols/config: internal `_value?: T`, `guard = new AsyncGuard<Result<T>>()`, `getOrCreate(factory)`, `value` getter, and `reset()`.
- Dependencies/integration: built on `AsyncGuard`; uses `Result<T>` plus `okResult()` from `result` so failures can be returned without poisoning the cache.
- Risks/study notes: only successful `Result.ok` values are cached; factories returning failures are retried on the next call. As written, `undefined` cannot be distinguished from “not initialized yet,” so caching `T = undefined` is not supported.
