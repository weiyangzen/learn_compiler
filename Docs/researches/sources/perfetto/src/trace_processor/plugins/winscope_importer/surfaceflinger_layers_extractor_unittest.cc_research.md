# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor_unittest.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor_unittest.cc`
- Purpose: validates id extraction and draw-order logic.
- Important coverage: duplicates/missing ids, pure z-order sorting, hierarchy-scoped sorting, relative layers, negative z handling, layer-id tie-breaks.
- Dependencies: `SnapshotProtoBuilder` test helper, GTest.
- Integration role: executable spec for extractor semantics used downstream by visibility/rect code.
- Risks: tests cover ordering logic but not malformed parent references or cycles.
- Study notes: expected order is top-to-bottom; helper converts results to layer-id vectors for easy assertions.
