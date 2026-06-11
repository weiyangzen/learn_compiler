# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_parser.cc`
- Purpose: full parser for SurfaceFlinger layer snapshots, displays, per-layer rows, computed visibility, and computed rects.
- Important symbols: `Parse` inserts snapshot row, parses displays, derives `layers_by_id` and `layers_top_to_bottom`, runs `VisibilityComputation` and `RectComputation`, then parses each layer with computed metadata; `ParseSnapshot` uses allowed-field filtering; `InsertLayerRow` populates core columns such as parent, radii, composition type, `is_missing_z_parent`, and rect ids.
- Dependencies: args/stats infrastructure, extractor, visibility/rect computations, geometry trackers, winscope proto-name mapping.
- Integration role: central SurfaceFlinger importer path feeding several Winscope tables.
- Risks: raw proto base64 stored at snapshot and per-layer level; `allowed_fields.value()` assumes mapping exists; computed visibility/rect lookups are conditional on `has_id()`, so malformed ids degrade silently.
- Study notes: visibility reasons and blocking-layer ids are emitted as repeated args (`visibility_reason[i]`, `occluded_by[i]`, etc.), not dedicated columns.
