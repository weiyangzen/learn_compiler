# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_rect_computation.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_rect_computation.h`
- Purpose: declares ViewCapture rect computation.
- Important symbols: `RectComputation::Compute`, `InsertTraceRectRow`, aliases `TraceRectTableId`, `ViewDecoder`.
- Dependencies: ViewCapture pbzero, winscope geometry/rect tracker/tables.
- Integration role: helper module invoked by `ViewCaptureParser`.
- Risks: contains an apparently stale `SurfaceFlingerRects` struct unrelated to ViewCapture and unused in the visible implementation.
- Study notes: return value is a simple `node_id -> trace_rect_id` map consumed when inserting view rows.
