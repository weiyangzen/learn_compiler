# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_unordered_map.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_unordered_map.cpp`
- Purpose: conformance tests for `concurrent_unordered_map` and `concurrent_unordered_multimap`, including member types, basic/concurrent operations, move semantics, initializer lists, node handling, allocator traits, heterogeneous overloads, CTAD, comparisons, and merge.
- Important symbols/config: `AllowMultimapping` marks multimap behavior; `test_member_types` also validates transparent key-equality selection through `hasher_with_transparent_key_equal`; `CumapTraits`/`CumultimapTraits` provide container adapters for generic move tests.
- Dependencies: `oneapi/tbb/concurrent_unordered_map.h` and shared helper suite in `common/concurrent_unordered_common.h`.
- Integration role: exercises the unordered associative API surface and its STL-like modern C++ features while relying on shared helpers for deeper behavioral checks.
- Risks/study notes: this file is thinner than `concurrent_hash_map.cpp`; it verifies API and generic container semantics rather than accessor-heavy internal synchronization behavior. The CTAD block is detailed and useful for constructor signature study.
