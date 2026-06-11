# Research: sources/mold/third-party/tbb/test/tbb/test_priority_queue_node.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_priority_queue_node.cpp`
- Purpose: specification/regression tests for `tbb::flow::priority_queue_node`, covering ordering, reservation semantics, edge chaining, copy construction, deduction guides, node-set APIs, and `try_put_and_wait`.
- Important symbols:
  - `spin_try_get`: busy-waits until `try_get` succeeds.
  - `parallel_puts`, `parallel_gets`, `parallel_put_get`: concurrency stress helpers. Values are encoded as `N*thread + offset`, and consumers assert descending priority order.
  - `test_reservation`: validates `try_reserve/try_release/try_consume` and single outstanding reservation behavior.
  - `test_parallel` and `test_serial`: core behavioral tests for direct use and chained nodes (`q -> q2 -> q3`).
  - `test_pqueue_node_try_put_and_wait`: detailed scenarios for push, pull, and reserve paths through generic helpers from `test_buffering_try_put_and_wait.h`.
- Dependencies/configuration:
  - Depends on `tbb/flow_graph.h`, `tbb/global_control.h`, and common graph test helpers (`graph_utils.h`, `test_follows_and_precedes_api.h`).
  - Feature-gated blocks:
    - `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`
    - `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`
    - `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`
- Integration role: validates flow-graph buffering semantics specific to priority ordering; complements analogous queue/sequencer tests.
- Risks:
  - `spin_try_get` is an unbounded spin loop and can hang hard if the graph stops making progress.
  - Comments say “FIFO relative to sender” in some places, but assertions actually validate priority order for the node’s externally observed output.
  - `test_parallel_gets` only checks strict local monotonic decrease, not full global provenance.
- Study notes:
  - `wait_message` is intentionally a low-priority value so `try_put_and_wait` completion can be tested after all higher-priority items.
  - Copy-constructor test expects copied node state to be empty and successor registration to work independently.
  - This file is a good contrast point with `test_queue_node.cpp`: same harness shape, different ordering expectations.
