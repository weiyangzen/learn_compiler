# Research: sources/perfetto/ui/src/base/monitor.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/monitor.ts`
- Purpose: change detector over a fixed set of reducers producing immutable values.
- Important symbol: `Monitor.ifStateChanged(callback?)`.
- Dependencies: none.
- Integration role: cheap memoization/change-trigger helper for UI state observation.
- Risks: comparison is strict reference/primitive inequality only; mutable objects that change in place will not trigger.
- Study notes: first invocation usually reports change because cached values start as `undefined`.
