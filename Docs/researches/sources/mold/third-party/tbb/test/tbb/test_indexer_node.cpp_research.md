# Research: sources/mold/third-party/tbb/test/tbb/test_indexer_node.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_indexer_node.cpp`
- Purpose: broad correctness test for `tbb::flow::indexer_node`, covering serial/parallel delivery, multi-port fan-in, follows/precedes preview API, deduction guides, and `try_put_and_wait`.
- Important symbols/configuration: constants `Count`, `MaxPorts`, `MaxNInputs`; recursive templates `input_node_helper`, `serial_queue_helper`, `generate_test`; `outputCheck` matrix records per-port/per-value coverage; `test_deduction_guides` and preview-gated APIs expand compile-time coverage.
- Dependencies: `tbb/flow_graph.h` plus harness headers `common/utils_assert.h` and `common/test_follows_and_precedes_api.h`.
- Integration role: stresses the tagged-union output behavior of `indexer_node` across arities and input types, which is relevant for flow-graph dispatch composition.
- Risks: uses global mutable test state (`outputCheck`, `all_input_nodes`, `last_index_seen`); ordering assumptions differ between serial and parallel paths; large template surface can produce heavy compile times/object size.
- Study notes: the key invariant is that each output carries the correct `tag()` and value mapping back to its originating port; the helper recursion mirrors the node’s variadic port structure.
