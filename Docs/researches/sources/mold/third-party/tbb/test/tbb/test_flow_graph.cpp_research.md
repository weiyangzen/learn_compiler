# Research: sources/mold/third-party/tbb/test/tbb/test_flow_graph.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_flow_graph.cpp`
- **Purpose:** General non-EH flow-graph white-box tests for wait counting, graph iteration, concurrent node lifetime, and arena affinity of graph-spawned work.
- **Important symbols/config:** `decrement_wait` exercises `graph.reserve_wait()`/`release_wait()`. `my_int_buffer` wraps `buffer_node<int>` so vectors can own graph nodes. `AddRemoveBody` plus `SpinBarrier` stress concurrent node creation/destruction while iterating the graph. `check_arena()` and `nodes_test_functor` validate that node tasks execute in the caller’s arena context rather than a different initialized arena.
- **Dependencies:** `tbb/flow_graph.h`, `task_arena`, common `graph_utils`, `SpinBarrier`, and `NativeParallelFor`.
- **Integration role:** Covers internal graph bookkeeping: iterator stability/counting, wait-count semantics, and correct scheduling context for node execution. This complements the heavier exception tests with lower-level structural checks.
- **Risks:** Several assertions are white-box counts of nodes currently registered in a graph. `test_graph_arena()` is effectively a hang-avoidance regression: success means work remained visible to the waiting arena. The final `"graph iterator"` test compares iterators from different graphs; one node is constructed on `g` even after `g2` is created, so the check is weaker than it looks.
- **Study notes:** The iterator tests rely on graph-node lifetime side effects from constructors/destructors. The arena test is the best place to inspect how flow-graph tasks bind to the current execution arena.
