# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_invoke.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_invoke.cpp`
- Purpose/coverage: compact test for `parallel_invoke` correctness with 2–10 callables, lambda and function-pointer support, worker sleep behavior, and long-run memory stability under repeated invoke-tree execution.
- Key symbols/integration/risk notes: `test_from_2_to_10_arguments`, shared `invoke_tree` from `parallel_invoke_common.h`, and `utils::GetMemoryUsage`; depends on `global_control` for limiting concurrency during the leak check. Risks are heap growth across repeated tree creation, arity-handling regressions in variadic overloads, and incorrect task teardown after deep nested invocation.
