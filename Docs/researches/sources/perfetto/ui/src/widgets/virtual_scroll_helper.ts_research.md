# Research: sources/perfetto/ui/src/widgets/virtual_scroll_helper.ts

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/src/widgets/virtual_scroll_helper.ts`
Purpose: scroll/resize helper that maintains overdraw “zones” for virtualized content and optionally predicts motion from scroll velocity; important symbols are `VirtualScrollHelper`, `VirtualScrollHelperZoneConfig`, `calculatePredictiveOffset`, `recalculatePuckRect`, and `getTargetPuckRect`. Dependencies: `DisposableStack`, `Rect2D`, `Vector2D`, browser `ResizeObserver`, and scroll events; integration role is driving rectangle updates for components like `VirtualCanvas`. Risks/study notes: velocity compensation is only applied on the Y axis in the constructor path, thresholds/smoothing are hard-coded heuristics, and repeated callback-triggered relayout could cause churn if zone callbacks are expensive.
