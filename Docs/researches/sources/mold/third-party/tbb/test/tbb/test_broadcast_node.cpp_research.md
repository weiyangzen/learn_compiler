# Research: sources/mold/third-party/tbb/test/tbb/test_broadcast_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_broadcast_node.cpp`
Purpose: tests `broadcast_node` serial/parallel fan-out, copy construction, reset behavior, follows/precedes APIs, deduction guides, and preview `try_put_and_wait`. Important symbols are `counting_array_receiver`, `native_body`, `run_parallel_broadcasts`, and the `try_put_and_wait` scenario builders.
Dependencies/integration: uses internal graph task aliases (`detail::d2::graph_task`, `SUCCESSFULLY_ENQUEUED`) plus public flow-graph APIs and shared try_put_and_wait logic. Risks/study notes: this file mixes public conformance with internals-sensitive graph receiver plumbing; the `try_put_and_wait` tests encode detailed scheduler/order expectations, so they are especially useful when reviewing buffer/continuation semantics.
