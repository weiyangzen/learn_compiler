# Research: sources/mold/third-party/tbb/test/tbb/test_concurrent_vector.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_concurrent_vector.cpp`
Purpose: extensive test coverage for `tbb::concurrent_vector`: sorting/iterators, range-for support, move-range growth, SIMD element alignment, parallel prime collection, allocator propagation, generic type support, safe-vs-unsafe concurrent operations, exception safety, reductions, high-concurrency growth races, and resize regressions. Important symbols: `c_vector_type` traits, `TestSerialGrowByWithMoveIterators`, global `Primes` with `FindPrimes`, `TestConcurrentOperationsWithUnSafeOperations`, `reduce_vector`, `TypeTester`/`Examine`, and the high-contention `grow_by` stress test. Dependencies: a broad set of `common/*` helpers plus `parallel_for`, `parallel_reduce`, `tick_count`, and concurrency-limit utilities. Integration role: this is the main behavioral/regression net for segmented storage growth semantics and iterator/range compatibility. Risks/study notes: several tests intentionally mix documented thread-safe APIs with “unsafe” operations like `shrink_to_fit`, `clear`, and `resize` under custom synchronization; those sections are specifically guarding historical hangs and allocator accounting bugs.
