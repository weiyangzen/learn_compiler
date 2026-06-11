# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_utils_unittest.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_utils_unittest.cc`
- Purpose: tests core layer utility semantics.
- Important coverage: root-layer detection, hidden-by-policy rules, bounds cropping, corner-radius extraction across field variants.
- Dependencies: test builders, geometry comparison helpers, GTest.
- Integration role: guards the inline utility layer that many higher-level computations depend on.
- Risks: visible test surface is focused; no coverage here for transform reconstruction or display helpers.
- Study notes: `ConvertToLayerProto` extracts the first layer from a serialized snapshot, keeping tests compact.
