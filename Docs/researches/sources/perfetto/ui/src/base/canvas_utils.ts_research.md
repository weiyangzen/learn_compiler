# Research: sources/perfetto/ui/src/base/canvas_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/canvas_utils.ts`
- Purpose: small CanvasRenderingContext2D helpers.
- Important symbols: `drawDoubleHeadedArrow`, overloaded `canvasClip`, and `canvasSave` returning a `Disposable`.
- Dependencies: `Size2D` and `Point2D` types from `geom`.
- Integration role: convenience layer for canvas drawing and RAII-style save/restore with `using`.
- Risks: `canvasClip` mutates the current clip without saving/restoring; caller must manage state. `drawDoubleHeadedArrow` hardcodes arrowhead geometry.
- Study notes: overloads allow either rect-like objects or raw coordinates for clipping.
