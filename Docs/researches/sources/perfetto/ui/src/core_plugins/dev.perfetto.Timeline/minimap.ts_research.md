# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/minimap.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/minimap.ts`
- Purpose: renders the trace minimap: top tick labels, aggregated per-row load bands, visible-window shading, and draggable selection brushes.
- Important symbols/config: `HEADER_HEIGHT_PX`, `HANDLE_SIZE_PX`, `Minimap`, `renderBrushes`, `renderCanvas`, `renderTimestamp`, and small Mithril components `SelectionArea`, `DragHandle`, `Brush`.
- Dependencies/integration: uses `VirtualOverlayCanvas`, `TimeScale`, `HighPrecisionTimeSpan`, timeline state (`visibleWindow`, `moveStart`, `moveEnd`, `pan`, `setVisibleWindow`), trace minimap data, and gridline helpers.
- Risks/study notes: `renderBrushes` imperatively `m.render`s into a DOM ref on each canvas redraw, so DOM/canvas synchronization is intentional but stateful. Only major ticks get labels. `renderTimecode` currently draws a single line despite the comment mentioning two-line formatting.
