# Research: sources/perfetto/ui/src/base/deferred_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/deferred_unittest.ts`
- Purpose: verifies resolve/reject behavior and microtask timing expectations.
- Important coverage: post-`resolve()` callback runs asynchronously, resolution with value, rejection propagation.
- Dependencies: `defer`, `Deferred`.
- Integration role: confirms callers can depend on native promise semantics despite the wrapper.
- Risks: no multiple-resolve/reject tests.
- Study notes: first test specifically proves `then` handlers do not run synchronously.
