# Research: sources/mold/third-party/tbb/test/tbb/test_flow_graph_priorities.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_flow_graph_priorities.cpp`
- **Purpose:** Tests scheduler behavior for flow-graph node priorities, including precedence, async interaction, isolation, nested graphs, bypassed successors, and exceptions.
- **Important symbols/config:** `TaskInfo`, `g_task_info`, and `g_task_num` record observed execution order. `node_priority_t(...)` and `no_priority` are the key runtime knobs. Coverage is split across namespaces: `PriorityNodesTakePrecedence`, `ThreadsEagerReaction`, `LimitingExecutionToPriorityTask`, `NestedCase`, `BypassPrioritizedTask`, `ManySuccessors`, and `Exceptions`.
- **Core scenarios:** Statistical ordering of prioritized vs ordinary `function_node`/`multifunction_node`/`continue_node`; async tasks re-entering a graph via `async_node` and a service thread; prioritized work wrapped in `this_task_arena::isolate`; nested prioritized inner graphs in same/different arenas; bypassed high-priority successors beating spawned lower-priority tasks; mixes of many priority and non-priority successors; graph cancellation on exceptions.
- **Dependencies:** `tbb/flow_graph.h`, `parallel_for`, `task_arena`, `global_control`, concurrency-limit helpers, `SpinBarrier`, `tick_count`, STL threading/random utilities.
- **Integration role:** This is a scheduler-policy regression suite, not a pure functional graph test. It probes whether priority metadata materially affects task dispatch under contention and nested execution.
- **Risks:** Many assertions are probabilistic or timing-sensitive. Some checks accept a failure ratio up to 10%, several tests use spinning/barriers/shuffles, and async behavior depends on having spare hardware capacity. The async-thread case is skipped at full hardware concurrency.
- **Study notes:** The file is valuable for understanding what TBB priority does and does not guarantee: precedence is expected, strict total ordering is not. `LimitingExecutionToPriorityTask` and `BypassPrioritizedTask` capture the sharpest semantic expectations.
