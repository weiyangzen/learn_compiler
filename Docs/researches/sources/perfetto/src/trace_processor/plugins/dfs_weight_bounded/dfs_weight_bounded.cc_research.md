# Research: sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/dfs_weight_bounded.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/dfs_weight_bounded.cc`
Implements `__intrinsic_dfs_weight_bounded` as a `StaticTableFunction` over repeated-field protobuf blobs representing edges, roots, and target weights. Key parts are protobuf decoding, `ParseSourceToDestionationsMap`, `ParseRootToMaxWeightMap`, and iterative DFS with floor/ceiling weight semantics; risks include dependence on producer-side `RepeatedField` encoding, traversal order affecting which node crosses the threshold, and a misspelled helper name (`Destionations`) that hints this code has had limited cleanup.
