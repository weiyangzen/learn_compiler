# Research: sources/mold/third-party/tbb/test/conformance/conformance_split_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_split_node.cpp`
Purpose: validates `split_node` tuple fan-out, non-buffering-on-rejection, copy-construction edge isolation, base-class relationships, and `output_ports()` type exposure. Important symbols are `my_input_tuple`, `my_split_type`, and use of `output_port<N>(node)` to individually inspect split outputs.
Dependencies/integration: depends on `conformance_flowgraph.h` message/test receiver helpers and core flow-graph tuple APIs. Risks/study notes: the rejection test is valuable because it verifies discarded values are not left retrievable after all successors reject; copy-constructor coverage focuses on graph topology, not internal buffering.
