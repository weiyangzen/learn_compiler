# Research: sources/mold/third-party/tbb/test/tbb/test_queue_node.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_queue_node.cpp`
- Purpose: behavioral tests for `tbb::flow::queue_node`, emphasizing FIFO semantics, reservation APIs, concurrent producer/consumer correctness, chaining, deduction guides, node-set APIs, and `try_put_and_wait`.
- Important symbols:
  - `spin_try_get`: busy-wait with a missed-wakeup mitigation; after 1,000,000 failed polls it enqueues a dummy task in the current arena.
  - `touches<T>`: tracks per-thread observations to ensure each item is seen once and in sender-relative order.
  - `parallel_puts`, `parallel_gets`, `parallel_put_get`: concurrency stress harness.
  - `test_reservation`: uses older queue-node reservation names (`reserve_item`, `release_reservation`, `consume_reservation`) and validates FIFO reservation behavior.
  - `test_serial`, `test_parallel`, `test_queue_node_try_put_and_wait`: main coverage functions.
- Dependencies/configuration:
  - Same flow-graph/common helper stack as the priority-queue test.
  - Feature gates for node-set APIs, deduction guides, and `try_put_and_wait`.
  - Uses `CheckType<int>` and `Checker<T>` to validate object lifetime/destruction around buffered messages.
- Integration role: reference test for plain buffering semantics in the flow graph; its structure is mirrored by priority/sequencer tests.
- Risks:
  - `touches::validate_touches()` logs missing values but the strict assertion is commented out, so some loss cases could degrade into diagnostics rather than failures.
  - Busy-spin polling can still be slow/flaky under scheduler starvation despite the dummy-task workaround.
  - Mixed use of `reserve_item` in one test and `try_reserve` in another reflects API compatibility coverage and may be confusing when tracing semantics.
- Study notes:
  - Order checks are sender-relative, not total global FIFO across all producers.
  - The explicit “reserved queue_node” test verifies that reservation blocks both second reservation and `try_get`.
  - This file is a close baseline for comparing against `priority_queue_node` and `sequencer_node`.
