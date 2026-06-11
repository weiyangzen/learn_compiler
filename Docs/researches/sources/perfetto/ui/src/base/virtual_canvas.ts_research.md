# Research: sources/perfetto/ui/src/base/virtual_canvas.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/virtual_canvas.ts`
Purpose: implement a “floating canvas” over a scroll viewport to simulate very large canvases beyond browser size limits. Important symbols: `VirtualCanvas`, overdraw/tolerance options, cached `canvasRect`/`viewportRect`/`viewportLimits`, layout/resize listeners, and `overlapsCanvas()`. Dependencies/integration: uses `DisposableStack`, `Rect2D`, `ResizeObserver`, DOM scroll/size events; intended for scrollable track-like surfaces. Risks/study notes: repaint responsibility is pushed to listeners after move/resize; DPR changes also trigger resize flow; target element overflow is forcibly hidden.
