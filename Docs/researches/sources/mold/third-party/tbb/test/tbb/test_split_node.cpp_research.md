# Research: sources/mold/third-party/tbb/test/tbb/test_split_node.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_split_node.cpp`
- Purpose: tests for `tbb::flow::split_node`, including tuple fan-out across many tuple arities/types, serial and parallel feeding, node-set APIs, deduction guides, and `try_put_and_wait`.
- Important symbols:
  - `tuple_helper<N>`: recursively populates tuple elements with deterministic per-index values (`i * (element_index+1)`).
  - `my_input_body<TupleType>`: `input_node` body generating a subsequence of tuples; multiple producers interleave arithmetic progressions.
  - `sink_node_helper<ELEM, SType>`: recursive helper that allocates `queue_node` sinks for each output port, validates received values, and tears down edges.
  - `parallel_test<SType>` and `serial_test<SType>`: reusable test drivers over varying `split_node<tuple<...>>` types.
  - `test_follows_and_precedes_api`: validates bulk wiring via `follows(...)` and `precedes(...)`.
  - `test_try_put_and_wait`: specific ordering test for broadcast from tuple ports into two function nodes, including reentrant puts from processing of `wait_message`.
- Dependencies/configuration:
  - Uses `tbb/flow_graph.h` plus common graph/assert helpers.
  - Tuple-size-dependent tests are controlled by `MAX_TUPLE_TEST_SIZE`.
  - Feature gates for node-set APIs, deduction guides, and `try_put_and_wait`.
- Integration role: wide template-surface coverage for tuple splitting behavior in flow graphs.
- Risks:
  - Uses global `flags` and `all_sink_nodes`, so tests assume serialized execution within the binary.
  - Validation maps values back to indices by division (`((int)v)/(ELEM+1)`); it depends on the specific tuple value-generation scheme.
  - `test_try_put_and_wait` relies on detailed task spawn ordering comments; it is tightly coupled to current scheduling/broadcast behavior.
- Study notes:
  - `split_node` outputs are validated independently per port; this is primarily a fan-out correctness test, not a join/correlation test.
  - Parallel input coverage scales producers from `1` to `MaxNInputs`, stressing ordering-insensitive completeness.
  - The port-reference helper `test_output_ports_return_ref` indicates API-level expectations around `output_port<N>` accessors.
