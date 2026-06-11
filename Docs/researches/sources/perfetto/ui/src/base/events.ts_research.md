# Research: sources/perfetto/ui/src/base/events.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/events.ts`
- Purpose: minimal typed event source/listener abstraction with disposable subscriptions.
- Important symbols: `EvtListener`, `Evt`, `EvtSource.addListener`, `EvtSource.notify`.
- Dependencies: `Disposable` protocol only.
- Integration role: internal pub/sub primitive for stateful UI components without heavier reactive infrastructure.
- Risks: listener array is iterated directly, so mutations during notification may affect traversal order; `notify` swallows listener failures via `Promise.allSettled`.
- Study notes: `addListener` disposal removes by `indexOf`, so duplicate listener functions would remove one occurrence at a time.
