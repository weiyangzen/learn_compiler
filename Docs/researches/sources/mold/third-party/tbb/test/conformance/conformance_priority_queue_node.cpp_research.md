# Research: sources/mold/third-party/tbb/test/conformance/conformance_priority_queue_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_priority_queue_node.cpp`
Purpose: verifies `priority_queue_node` single-push forwarding, buffering, copy-construction, inheritance, and comparator-driven ordering. The local method test constructs `priority_queue_node<int, std::greater<int>>` and expects ascending retrieval because the comparator inverts the default priority order.
Dependencies/integration: uses the shared flow-graph conformance helpers from `conformance_flowgraph.h` via `CONFORMANCE_BUFFERING_NODES`/`CONFORMANCE_QUEUE_NODE`. Risks/study notes: local coverage is narrow and mostly validates ordering plus helper wiring; understanding comparator semantics is important because the test intentionally flips the usual max-heap intuition.
