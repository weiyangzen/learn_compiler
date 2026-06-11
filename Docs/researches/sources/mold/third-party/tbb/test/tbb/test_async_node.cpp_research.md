# Research: sources/mold/third-party/tbb/test/tbb/test_async_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_async_node.cpp`
Purpose: large integration/regression suite for `flow::async_node`, covering basic async offload, copy/reset behavior, cancellation, spin avoidance, nested enqueueing, follows/precedes APIs, and concept constraints. Important symbols are `async_activity`, `counting_async_*_body`, `basic_test`, `spin_test`, `test_reset`, and the preview-only `AsyncActivity` helper for node-set APIs.
Dependencies/integration: uses `tbb/flow_graph.h`, `task.h`, `global_control.h`, many common graph/test helpers, and optional preview macros such as `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`; it exercises gateway methods `reserve_wait`, `release_wait`, and `try_put`. Risks/study notes: the file is heavily stateful with many globals/counters and multiple service threads, so debugging failures requires tracing graph reset flags and gateway reservation semantics carefully; it is one of the most behaviorally rich tests in this subset.
