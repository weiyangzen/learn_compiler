# Research: sources/perfetto/ui/src/base/disposable_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/disposable_unittest.ts`
- Purpose: validates LIFO disposal and bridging of sync disposables into async stack.
- Important coverage: order `[1,2,3]`, async sequencing, and acceptance of plain `Disposable` in `AsyncDisposableStack`.
- Dependencies: `AsyncDisposableStack`, `DisposableStack`.
- Integration role: protects cleanup semantics relied on by many RAII-style helpers.
- Risks: no tests for `move`, `adopt`, or repeated disposal.
- Study notes: third test only checks that sync disposable usage in async stack does not throw.
