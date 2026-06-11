# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_rect_computation.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_rect_computation.cc`
- Purpose: computes trace-rect rows for SurfaceFlinger layer bounds and input regions.
- Important symbols: invalid-bounds reconstruction from display sizes, display-transform extraction, opacity inference, `TryInsertBoundsRect`, `TryInsertInputRect`, `InsertLayerTraceRectRow`, `InsertInputTraceRectRow`.
- Dependencies: geometry primitives/transforms/regions, layer/display helpers, rect/transform trackers, winscope tables, input-window proto fields.
- Integration role: converts parser-visible layer state into visualization-ready rects with depth, opacity, transform, spy, and fill-region data.
- Risks: assumes `computed_visibility_.find(layer.id())` succeeds; invalid-bounds heuristics are approximate and platform-coupled; input rects are always inserted when input info exists, even for odd/cropped frames.
- Study notes: z-depth is tracked independently for bounds and input rects per layer stack; invisible-but-valid bounds can still get rects unless recognized as sentinel invalid bounds.
