# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_rect_computation.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_rect_computation.h`
- Purpose: declares rect computation interface and result struct.
- Important symbols: `SurfaceFlingerRects {layer_rect, input_rect}`, `RectComputation::Compute`, default invalid bounds rectangle.
- Dependencies: visibility computation types, winscope geometry/trackers/tables.
- Integration role: shared computation module called by the parser.
- Risks: header contains an unrelated `SurfaceFlingerRects` name that is later mirrored elsewhere in other domains; can confuse readers.
- Study notes: `Compute` returns a per-layer-id map, not table rows directly.
