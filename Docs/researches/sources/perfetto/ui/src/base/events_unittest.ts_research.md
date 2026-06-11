# Research: sources/perfetto/ui/src/base/events_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/events_unittest.ts`
- Purpose: validates sync/async event delivery and listener disposal.
- Important coverage: void events, argument passing, async listener awaiting with `defer`, `DisposableStack` integration.
- Dependencies: `defer`, `DisposableStack`, `EvtSource`.
- Integration role: confirms `notify()` can be awaited for async listeners while still working synchronously for simple ones.
- Risks: tests call `ev.notify()` without awaiting in sync cases, relying on immediate synchronous invocation before returned promise settles.
- Study notes: after disposing a stack, new listeners can still be added and work.
