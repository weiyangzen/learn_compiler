# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_rect_computation.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_rect_computation.cc`
- Purpose: computes visualization rects for ViewCapture nodes from tree structure, position, scale, translation, and scroll offsets.
- Important symbols: `DEPTH_MAGNIFICATION = 4`; internal `ViewCaptureRect` stores derived rect and transform context for descendants; `MakeRect` composes parent shifts plus node translation/scaling; `Compute` walks views top-to-bottom and inserts `WinscopeTraceRectTable` rows.
- Dependencies: winscope geometry, rect tracker, trace storage, view pbzero decoder fields.
- Integration role: geometry backend for ViewCapture visualization tables.
- Risks: parent lookup fallback treats missing parent as root; this hides malformed hierarchies; depth is purely structural, not actual rendering z-order beyond extractor ordering.
- Study notes: opacity is sourced directly from `view.alpha()`, and rect rows use `group_id = 0` for all views.
