# Research: sources/perfetto/ui/src/components/tracks/counter_track.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/counter_track.ts`
- Purpose: high-performance counter renderer with configurable y-modes (`value`/`delta`/`rate`), y-range policies, shared ranges, mipmap-backed SQL aggregation, buffered fetching, hover, and settings menus.
- Important symbols: `CounterTrack`, `CounterTrackAttrs`, setting descriptors, `useData()`, `createMipmapTable()`, `fetchCounterData()`, `counterValueExpression()`, `counterDisplayLabel()`, `counterDisplayUnit()`.
- Dependencies/integration: uses `__intrinsic_counter_mipmap`, `QuerySlot`/`SerialTaskQueue`, `BufferedBounds`, `RangeSharer`, chunked task yielding, `renderer.drawStepArea(...)`, and optional background-priority feature flag.
- Risks/study notes: hover change detection uses `JSON.stringify()` per mouse move; `RangeSharer` only widens cached ranges and never shrinks them during a trace lifetime; numeric query results are stored as JS numbers/`Float32Array`, so very large values lose precision. `createMaterialized()` materializes the SQL source up front for expensive queries.
