# Research: sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull_bench.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull_bench.cpp`
- Purpose: Houses both serial and multiple parallel QuickHull variants for benchmarking implementation tradeoffs.
- Key symbols/configuration: Compile-time switches `USETBB` and `USECONCVEC`; serial helpers `FindXExtremum`, `SplitByCP`, `divide_and_conquer`, `quickhull`; parallel bodies `FillRNDPointsVector(_buf)`, `FindXExtremum`, `SplitByCP(_buf)`, `initialize`, `divide`.
- Dependencies/integration: Uses oneTBB `parallel_for`, `parallel_reduce`, optionally `concurrent_vector` or locked `std::vector`.
- Risks/study notes: Buffered bodies allocate fixed-size stack arrays sized by grain size and require `simple_partitioner`; comments explicitly acknowledge a race/UB concern around `grow_to_at_least` plus element construction in the sample-style path.
