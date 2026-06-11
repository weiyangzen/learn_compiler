# Research: sources/mold/third-party/tbb/test/common/graph_utils.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/graph_utils.h`
Large shared harness for flow-graph tests. It supplies type converters, multifunction emit helpers, executor/functor templates with concurrency accounting, fake receivers/senders, reset/reserving-node/lightweight-execution test helpers, and many globals used to coordinate graph behavior (`serial_fn_state0`, `g_body_count`, `g_lightweight_count`, etc.). Dependencies are broad: `flow_graph`, `task`, `null_rw_mutex`, concurrent containers, `spin_barrier`, threads/condition variables; risks are high complexity, namespace-scope mutable state, raw `new/delete` in mapped receivers, and subtle dependence on exact flow-graph semantics/cancellation timing.
