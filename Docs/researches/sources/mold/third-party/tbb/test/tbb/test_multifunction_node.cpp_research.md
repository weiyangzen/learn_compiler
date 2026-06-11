# Research: sources/mold/third-party/tbb/test/tbb/test_multifunction_node.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_multifunction_node.cpp`
- Purpose/coverage: validates `tbb::flow::multifunction_node` buffering, rejecting vs queueing policies, bounded/unbounded concurrency, body copying via `copy_body`, multi-output routing, follows/precedes constructors, deduction/constraints, and port reference behavior.
- Key symbols/integration/risk notes: central drivers are `buffered_levels`, `concurrency_levels`, `unlimited_concurrency`, `oddEvenBody`, and `run_multiport_test`; heavily depends on `common/graph_utils.h`, `harness_graph_multifunction_executor`, counting senders/receivers, and `spin_rw_mutex` to force in-flight saturation. Main risks are concurrency-limit violations, dropped/duplicated outputs across multiple predecessors/successors, incorrect copied-body state, and constructor/body concept regressions.
