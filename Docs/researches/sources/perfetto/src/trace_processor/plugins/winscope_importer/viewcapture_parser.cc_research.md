# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_parser.cc`
- Purpose: parses ViewCapture snapshots and per-view rows, including de-interned args, computed visibility, and computed rect ids.
- Important symbols: `Parse` inserts snapshot row, parses allowed snapshot fields with `ViewCaptureArgsParser`, stores de-interned iid mappings, computes top-to-bottom view order plus visibility/rect maps, then iterates `views()` through `ParseView`; `AddDeinternedData` persists each `(base64_proto_id, flat_key, iid, deinterned_value)` tuple.
- Dependencies: ViewCapture pbzero, args/stats infrastructure, view extractor/visibility/rect computations, rect tracker, winscope tables.
- Integration role: core ingestion path for UI hierarchy capture traces.
- Risks: computed maps are indexed with `find(node_id)->second` and assume extractor/computation covered every parsed view id; snapshot row passed to `AddDeinternedData` uses `row.base64_proto_id.value()` from pre-insert row state, relying on row field preservation.
- Study notes: de-interned data is stored both inline in args and separately in a dedicated table for reverse lookup/search.
