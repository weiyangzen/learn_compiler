# Research: sources/mold/third-party/tbb/test/tbb/test_buffering_try_put_and_wait.h

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_buffering_try_put_and_wait.h`
Purpose: shared helper header for preview `try_put_and_wait` tests on buffering nodes, modeling push, pull, and reserve-driven graph topologies under a single-thread arena. Important functions are `test_buffer_push`, `test_buffer_pull`, and `test_buffer_reserve`.
Dependencies/integration: included by node tests such as `test_buffer_node.cpp`; depends on `oneapi/tbb/task_arena.h`, `flow_graph.h`, and `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`. Risks/study notes: helpers intentionally force `task_arena(1)` to make ordering deterministic and separate work done during `try_put_and_wait` from work deferred to `wait_for_all`; understanding these helpers is necessary to interpret higher-level buffering-node wait semantics.
