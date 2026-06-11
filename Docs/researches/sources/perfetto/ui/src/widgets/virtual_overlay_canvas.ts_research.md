# Research: sources/perfetto/ui/src/widgets/virtual_overlay_canvas.ts

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/src/widgets/virtual_overlay_canvas.ts`
Purpose: Mithril component that hosts scrollable DOM content plus a viewport-sized floating canvas for large visualizations; important symbols are `VirtualOverlayCanvas`, `VirtualOverlayCanvasApi`, `VirtualOverlayCanvasDrawContext`, `VirtualOverlayCanvasAttrs`, `getScrollAxesFromOverflow`, and constants `CANVAS_OVERDRAW_PX`/`CANVAS_TOLERANCE_PX`. Dependencies: Mithril, `DisposableStack`, DOM helpers, geometry types, `VirtualCanvas`, `WebGLRenderer`, `Canvas2DRenderer`, and `Renderer`; integration role is bridging DOM layout/scrolling to a 2D or WebGL-backed drawing callback. Risks/study notes: redraw uses `assertExists` and will throw on stale API use, Canvas2D fallback allocates a fresh renderer per redraw, WebGL setup has no context-loss handling, and the code uses `using` transform scopes so toolchain support for explicit resource management matters.
