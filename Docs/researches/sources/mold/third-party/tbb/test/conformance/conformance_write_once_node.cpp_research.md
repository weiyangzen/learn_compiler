# Research: sources/mold/third-party/tbb/test/conformance/conformance_write_once_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_write_once_node.cpp`
Purpose: conformance coverage for `write_once_node`, mirroring overwrite-node-style tests for forwarding, buffering, copy construction, inheritance, validity state, and reserving-join integration. Most behavior is delegated to `conformance::test_*` helpers.
Dependencies/integration: uses `conformance_flowgraph.h` with `CONFORMANCE_BUFFERING_NODES` and `CONFORMANCE_OVERWRITE_NODE`, implying helper reuse across similar node categories. Risks/study notes: the `"write_once_node constructor"` test mistakenly constructs `overwrite_node<int>` instead of `write_once_node<int>`, so that case does not actually validate the intended constructor behavior.
