# Research: sources/mold/third-party/tbb/test/tbb/test_eh_flow_graph.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_eh_flow_graph.cpp`
- **Purpose:** Comprehensive exception-handling and reset test suite for `tbb::flow::graph` node types: `input_node`, `function_node`, `multifunction_node`, `continue_node`, buffering nodes, `join_node`, `split_node`, `indexer_node`, `limiter_node`, and related graph-wide exception behavior.
- **Important symbols/config:** `WaitThrow<Conc, T>` specializes wait/throw behavior for `serial`, `limited`, and `unlimited` concurrency modes. Reusable bodies (`test_input_body`, `absorber_body`, `multifunction_node_body`, `tuple_test_input_body`) are parameterized by throw-site and concurrency. `g_NumItems`, `nExceptions`, `g_TGCCancelled`, plus EH globals from `common/exception_handling.h`, drive result checks.
- **Core test structure:** Generic runners (`run_one_input_node_test`, `run_one_functype_node_test`, `run_one_join_node_test`, etc.) assemble small graphs, activate inputs, call `g.wait_for_all()`, then assert `graph.exception_thrown()`, `graph.is_cancelled()`, body counts from `copy_body`, and `g.reset()` state restoration.
- **Dependencies:** Uses `tbb/flow_graph.h`, `global_control`, optional `task_scheduler_observer`, `ConcurrencyTracker`, `CheckType` leak tracking, and exception macros. `copy_body` is central because many tests verify that node bodies and counters are reset correctly after failure.
- **Integration role:** Acts as a cross-node regression net for flow-graph runtime semantics: exception interception, cancellation propagation, item accounting, and node/graph reset behavior after both success and failure.
- **Risks:** Highly white-box and concurrency-sensitive. Many checks depend on exact graph topology and scheduler behavior. Some branches are compiler/platform-specific (`!EMSCRIPTEN`, GCC 4.1 skip). Randomized wakeup-message strings are diagnostic only, but failure interpretation still depends on runtime timing.
- **Study notes:** The file is template-heavy but repetitive: each node family follows the same pattern of input counts, sink counts, exception/cancellation flags, and post-`reset()` revalidation. `test_flow_graph_exception0()` is the key whole-graph case proving `wait_for_all()` rethrows once, then clears state on the next wait.
