# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_sort.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_sort.h`
Provides `parallel_sort` using a quicksort-style range for large inputs and `std::sort` for small ones. Important symbols are `quick_sort_range`, `quick_sort_pretest_body`, `quick_sort_body`, `parallel_quick_sort`, and concept checks for comparator/iterator/value movability. Depends on `parallel_for.h`, `blocked_range.h`, profiling, and STL algorithms/iterators. Integration role: parallelizes partitioning via `parallel_for`, with a pretest that avoids sorting already sorted input unless disorder is detected and cancellation triggers actual quicksort. Risks/study notes: comparator must model strict weak ordering in practice; partition code uses median heuristics and unchecked comparator quality, so bad comparators can violate assertions or partition invariants.
