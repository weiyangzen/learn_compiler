# Research: sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull_sample.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull_sample.cpp`
- Purpose: Presents the streamlined TBB buffered/concurrent-vector QuickHull variant intended as the main sample.
- Key symbols: `FillRNDPointsVector_buf`, `FindXExtremum`, `SplitByCP_buf`, `initialize`, `divide_and_conquer`, `quickhull`, main benchmarking loop.
- Dependencies/integration: Uses `concurrent_vector`, `parallel_for`, `parallel_reduce`, and helpers/constants from `convex_hull.hpp`.
- Risks/study notes: Same comment acknowledges a strict-UB race during `grow_to_at_least`/write; recursion in `divide_and_conquer` is serial within each split stage, so only point generation and partitioning are parallelized.
