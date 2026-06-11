# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_map.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_map.cpp`
- Purpose: conformance tests for ordered associative containers `concurrent_map` and `concurrent_multimap`.
- Important symbols/config: `AllowMultimapping` specialization informs shared helpers that duplicates are legal for `concurrent_multimap`; `map_type`/`multimap_type` use `LocalCountingAllocator`; `COMapTraits` and `COMultimapTraits` feed generic move/allocator test helpers.
- Dependencies: `oneapi/tbb/concurrent_map.h` and shared ordered-container test logic in `common/concurrent_ordered_common.h`.
- Integration role: this file mostly binds generic test infrastructure to the concrete ordered map types: member types, basic operations, concurrency, move support, initializer lists, node handling, allocator traits, heterogeneous overloads, CTAD, comparisons, and merge.
- Risks/study notes: the interesting behavior largely lives in the shared helper layer, so this file is best read as a matrix of required features rather than as standalone algorithmic logic. There is a duplicated test-case title string for `concurrent_multimap` move semantics.
