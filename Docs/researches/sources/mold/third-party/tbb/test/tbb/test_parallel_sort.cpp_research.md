# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_sort.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_sort.cpp`
- Purpose/coverage: tests `parallel_sort` across vectors, `concurrent_vector`, C arrays, span-like containers, custom minimal value/comparator types, default and stateful comparators, worker sleep behavior, and C++20 constraints for iterators, comparators, and container-based sequences.
- Key symbols/integration/risk notes: `Minimal`, `MinimalLessCompare`, `fill_ranges`, `parallel_sort_test_suite`, `minimal_span`, and `sort_array_test`; depends on `global_control`, iterator/concept helpers, and standard sorting as oracle. Risks are hidden reliance on more-than-minimal iterator/value operations, comparator forwarding issues for rvalue containers, and container overload acceptance for const/span-like wrappers.
