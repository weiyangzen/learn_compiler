# Research: sources/perfetto/ui/src/base/resize_observer.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/resize_observer.ts`
Purpose: tiny disposable wrapper around `ResizeObserver`. Important symbols: `SimpleResizeObserver` constructor and `[Symbol.dispose]()` cleanup. Integration role: standardizes observer lifecycle with project disposable patterns. Risk: callback is unthrottled; behavior is entirely browser-driven.
