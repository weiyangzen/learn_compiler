# Research: sources/mold/third-party/tbb/test/conformance/conformance_limiter_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_limiter_node.cpp`
- Purpose: conformance tests for `limiter_node`, focusing on threshold-based admission, broadcast, rejection/no-buffering, copy-constructor semantics, inheritance, and decrementer port behavior for typed counters and `continue_msg`.
- Important symbols/config: `input_msg` is copyable to support queue-node sinks; `limiter_node<int, int>` and `limiter_node<int, long long>` exercise decrement arithmetic and overflow-adjacent cases; the `decrementer()` tests cover negative deltas, reopen/close cycles, and message counting.
- Dependencies/integration: depends on `conformance_flowgraph.h` shared helpers and plain `flow_graph` nodes (`queue_node`, `make_edge`); this file isolates the flow-control semantics later reused in graph-reset tests.
- Risks/study notes: decrementer behavior is intentionally nontrivial, especially with large unsigned thresholds and signed decrement types; the copy-constructor test confirms that threshold state, not just constructor parameter, matters for observable behavior.
