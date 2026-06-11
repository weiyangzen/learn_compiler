# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation_unittest.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation_unittest.cc`
- Purpose: verifies visibility heuristics and reason emission.
- Important coverage: visible-region vs bounds fallback, hidden-by-policy/parent, zero alpha, empty buffer/no effects, null/empty visible region, occluded/covered/partially occluded behavior, layer-stack isolation.
- Dependencies: extractor helpers, test snapshot builder, `StringPool`, GTest.
- Integration role: executable specification for the nontrivial visibility rules used in parser output.
- Risks: no explicit tests for invalid transforms or display cropping in the visible subset.
- Study notes: reason assertions compare deinterned `StringPool` values in order, so test order documents reason-generation order.
