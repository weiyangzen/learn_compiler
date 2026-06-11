# Research: sources/mold/third-party/tbb/test/tbb/test_concurrent_unordered_map.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_concurrent_unordered_map.cpp`
Purpose: unordered-associative coverage for `tbb::concurrent_unordered_map` and `_multimap`, with emphasis on degenerate hashes, node merge, allocator behavior, and reserve regression. Important symbols: baseline and `degenerate_hash` type aliases, `CumapTraits`/`CumultimapTraits`, `UnorderedMapTypesTester`, `test_specific_types`, merge test `node_handling_tests::test_merge`, and `test_reserve_regression`. Dependencies: `common/concurrent_unordered_common.h`, `LocalCountingAllocator`, `NotAlwaysEqualAllocator`, and optional exception/concepts support. Integration role: validates behavior under worst-case hash distribution and confirms node-handle merge plus reserve(0) regression semantics for concurrent unordered maps. Risks/study notes: heavy reuse of common harness means this file is mainly an instantiation surface; degenerate-hash tests are the main stress path.
