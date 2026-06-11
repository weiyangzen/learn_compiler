# Research: sources/mold/third-party/tbb/test/tbb/test_flow_graph_whitebox.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_flow_graph_whitebox.cpp`
- Purpose: white-box regression/spec test for many `tbb::flow` nodes, focused on edge direction, predecessor/successor caches, `graph::reset`, `rf_clear_edges`, inactive-graph behavior, and `try_put_and_wait`-adjacent execution ordering.
- Important symbols/configuration: `#define private public` / `protected public` exposes internals from `tbb/flow_graph.h`; helpers like `TestSplitNode`, `TestBufferingNode`, `TestContinueNode`, `TestFunctionNode`, `TestJoinNode`, `TestLimiterNode`, `TestMultifunctionNode`, `TestIndexerNode`, `TestSequencerNode`, `TestInputNode`; many checks inspect members such as `my_successors`, `my_predecessors`, `my_current_count`, `my_threshold`.
- Dependencies: `common/test.h`, `common/utils.h`, `common/spin_barrier.h`, `common/graph_utils.h`, plus public TBB headers and internal-state assumptions from the flow-graph implementation.
- Integration role: this is a high-value ABI/behavior guard for mold’s vendored oneTBB copy because it asserts concrete internal invariants across node types, cancellation, reset modes, and inactive-graph semantics.
- Risks: extremely implementation-coupled; races are acknowledged in comments around rejecting `function_node`; tests depend on scheduler timing, explicit spinning, and private member names, so upstream internal refactors can break tests without changing public API.
- Study notes: the recurring pattern is “attach edge, force forwarding/reservation/reversal, inspect caches, then `reset` vs `reset(rf_clear_edges)`”; the inactive-graph cases near the end are especially useful for understanding deferred/non-propagating behavior.
