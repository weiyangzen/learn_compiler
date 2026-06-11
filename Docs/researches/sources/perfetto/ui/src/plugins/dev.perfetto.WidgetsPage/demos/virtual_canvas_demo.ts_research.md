# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/virtual_canvas_demo.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/virtual_canvas_demo.ts`
- Purpose: demonstrates `VirtualOverlayCanvas` as a scrollable container with canvas-based rendering over a very tall virtual area.
- Important symbols: `renderVirtualCanvas()`, fixed `width`, `rowCount = 65536`, `rowHeight = 20`, `onCanvasRedraw({ctx, canvasRect})`, and the spacer child sized to total content height.
- Dependencies/integration: uses Mithril, `VirtualOverlayCanvas`, and the common showcase wrapper.
- Risks/study notes: redraw loops over all `rowCount` rows and only culls with `canvasRect.overlaps(rect)`, so the demo itself is O(total rows) per redraw despite the virtualized display concept. Good example of overlay API shape, less good as a scalable drawing pattern.
