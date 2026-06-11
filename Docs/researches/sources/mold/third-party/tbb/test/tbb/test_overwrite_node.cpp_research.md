# Research: sources/mold/third-party/tbb/test/tbb/test_overwrite_node.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_overwrite_node.cpp`
- Purpose/coverage: spec/regression tests for `tbb::flow::overwrite_node`, focusing on overwrite semantics, `is_valid`/`try_get`/`clear`, parallel puts, reserving-node behavior, cancellation during predecessor registration, follows/precedes, deduction guides, and `try_put_and_wait`.
- Key symbols/integration/risk notes: `simple_read_write_tests`, `parallel_read_write_tests`, `native_body`, and `test_overwrite_node_try_put_and_wait`; depends on `flow_graph`, graph test harness receivers, and shared helper `test_buffering_try_put_and_wait.h`. Risks include stale-value exposure after `clear`, lost messages when successors are detached or rejecting, infinite pull loops unless the buffer is explicitly cleared, and cancellation of internally spawned edge-reversal tasks.
