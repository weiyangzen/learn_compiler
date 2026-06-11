# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_pipeline.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_pipeline.cpp`
- Purpose/coverage: deep `parallel_pipeline` test matrix across filter mode combinations, pointer/non-pointer specialization paths, lambda and composed-filter syntax, task-group-context overloads, filter copy/move lifetime, and leak accounting for internal `filter_node` allocations.
- Key symbols/integration/risk notes: global counters plus `input_filter`, `middle_filter`, `output_filter`, `free_on_scope_exit`, `fill_chain`, `run_filter_set`, and `run_lambdas_test`; depends on `parallel_pipeline.h`, `flow_control`, placement-new buffer recycling, and `DestroyedTracker`/`CheckType` harness types. Risks include filter lifetime bugs from chaining temporaries, incorrect specialization dispatch for pointer pipelines, buffer exhaustion/leaks, and token-count assumptions under concurrent execution.
