# Research: sources/perfetto/ui/src/base/disposable_stack.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/disposable_stack.ts`
- Purpose: local implementations of TC39 `DisposableStack` and `AsyncDisposableStack`.
- Important symbols: `use`, `defer`, `adopt`, `move`, `[Symbol.dispose]`, `[Symbol.asyncDispose]`, `disposed`.
- Dependencies: `Disposable` / `AsyncDisposable` protocol symbols.
- Integration role: standardized cleanup aggregation for DOM listeners, transforms, temporary resources, and async teardown.
- Risks: TODO notes missing error suppression/aggregation behavior from the proposal; `move()` transfers resources but not `isDisposed`; `use()` on `AsyncDisposableStack` silently ignores values lacking dispose methods.
- Study notes: disposal order is LIFO via `.pop()`, matching stack semantics.
