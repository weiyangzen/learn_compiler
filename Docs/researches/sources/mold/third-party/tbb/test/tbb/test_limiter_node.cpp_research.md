# Research: sources/mold/third-party/tbb/test/tbb/test_limiter_node.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_limiter_node.cpp`
- Purpose/coverage: exhaustive `tbb::flow::limiter_node` regression/spec test covering serial and parallel acceptance limits, decrementer semantics, copy construction, lost-message recovery, no-successor behavior, `try_put_and_wait`, node-set APIs, deduction guides, and a deallocation regression involving `small_object_pool`.
- Key symbols/integration/risk notes: helper receivers (`serial_receiver`, `parallel_receiver`), `empty_sender`, `put_body`/`put_dec_body`, `test_multifunction_to_limiter`, `test_decrementer`, `test_decrement_while_try_put_task`; depends on `tbb/flow_graph.h`, `task_arena`, preview macros, and common harnesses. Risks probed are counter overflow/underflow, decrement-before-put races, dropped buffered messages after successor removal, graph reset behavior, and cancellation/finalization edge cases. Study `decrementer()` as the main control surface and the tests using custom decrement types (`int`, `long long`).
