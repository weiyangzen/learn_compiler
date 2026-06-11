# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor.cc`
- Purpose: derives convenient layer orderings from a `LayersProto`: by id map and top-to-bottom draw order.
- Important symbols: `ExtractLayersById` ignores missing/duplicate ids; `ExtractLayersTopToBottom` builds root ids and `child_ids_by_z_parent`, then recursively orders children using `ExtractBottomToTop` and `SortByZThenLayerId`.
- Dependencies: `LayerDecoder`, layer helper `IsRootLayer`, STL sort/reverse/unordered_map.
- Integration role: foundational preprocessing reused by visibility and rect computations.
- Risks: duplicate ids are silently ignored after first insert; output ordering depends on recursive assumptions about `parent` vs `z_order_relative_of`.
- Study notes: algorithm implements documented SurfaceFlinger draw order where negative-z children are visited before parent and non-negative-z children after parent.
