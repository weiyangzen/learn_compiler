# Research: sources/perfetto/ui/src/base/shared_disposable.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/shared_disposable.ts`
Purpose: add reference counting to an `AsyncDisposable` so multiple consumers can share one underlying resource. Important symbols: `SharedAsyncDisposable.wrap()`, `clone()`, `get()`, `isDisposed`, and `[Symbol.asyncDispose]()` decrement/final-dispose logic. Dependencies/integration: uses `assertFalse` for misuse detection and fits modern `await using` patterns. Risks/study notes: double-dispose and clone-after-dispose are treated as programmer errors, not no-ops.
