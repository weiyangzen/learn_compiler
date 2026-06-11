# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_sort.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_sort.cpp`
Purpose: simple correctness checks for `parallel_sort` over iterator and range overloads with default and custom comparators. Important configuration is `vector_size = 10000` and randomized input generation through `rand()`.
Dependencies/integration: minimal dependencies on `common/test.h`, concurrency sweeps, `parallel_sort.h`, and `global_control`; this is a black-box API test. Risks/study notes: it checks sortedness only, not stability or determinism; use of `rand()` without explicit seeding means runs are pseudo-random but not controlled here.
