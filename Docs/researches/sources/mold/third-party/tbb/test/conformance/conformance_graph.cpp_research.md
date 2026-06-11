# Research: sources/mold/third-party/tbb/test/conformance/conformance_graph.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_graph.cpp`
- Purpose: graph-level conformance for `oneapi::tbb::flow::graph`, focused on `reset` modes (`rf_reset_protocol`, `rf_clear_edges`, `rf_reset_bodies`) and cancellation semantics across diverse node types.
- Important symbols/config: targeted helpers `test_continue_node_rf_reset_protocol`, `test_input_node_rf_reset_protocol`, `test_functional_nodes_rf_reset_protocol`, `test_buffering_nodes_rf_reset_protocol`, `test_nodes_with_body_rf_reset_bodies`, `test_limiter_node_rf_reset_protocol`, `test_join_node_rf_reset_protocol`.
- Dependencies/integration: uses many node classes from `flow_graph` and shared bodies from `conformance_flowgraph.h`; this file is the integration point that verifies graph-wide state reset behavior across node families covered separately in node-specific tests.
- Risks/study notes: `rf_reset_protocol` checks are easy to misunderstand because some bodies intentionally do not run until pending work drains after reset; `graph cancel` explicitly verifies buffered message dropping in a serial `function_node`, so semantics are scheduler-visible rather than purely structural.
