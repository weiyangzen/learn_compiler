# Research: sources/perfetto/ui/src/components/related_events/arrow_visualiser.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/related_events/arrow_visualiser.ts`
- Purpose: draws curved arrows between related events across tracks, optionally targeting slice depth centers.
- Important symbols: `ArrowPoint`, `ArrowConnection`, `ArrowVisualiser.draw()`, `getYCoordinate()`.
- Dependencies/integration: uses `drawBezierArrow()`, `TimeScale`, current rendered `TrackBounds`, and optional `renderer.getSliceVerticalBounds(depth)` from track renderers.
- Risks/study notes: only connections whose start and end tracks are currently rendered are drawn; no explicit clipping/culling beyond that; depth lookup silently falls back to track center if unsupported.
