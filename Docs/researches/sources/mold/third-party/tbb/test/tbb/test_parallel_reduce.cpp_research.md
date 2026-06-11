# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_reduce.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_reduce.cpp`
- Purpose/coverage: tests `parallel_reduce` and `parallel_deterministic_reduce` for numeric correctness, body/range splitting semantics, unsupported-partitioner exclusion, cancellation across overloads, and C++20 constraints for imperative and functional forms.
- Key symbols/integration/risk notes: `ParallelSumTester`, `MinimalRange`/`FooBody`, and cancellation runners `ParallelReduceRunner`/`ParallelDeterministicReduceRunner`; depends on shared `parallel_reduce_common.h`, cancellation harnesses, partitioners, and `global_control`. Risks are improper body lifecycle on split/join, accidental support for forbidden partitioners in deterministic reduce, and overload-specific cancellation inconsistencies.
