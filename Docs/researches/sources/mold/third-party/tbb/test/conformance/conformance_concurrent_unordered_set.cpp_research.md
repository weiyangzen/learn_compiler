# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_unordered_set.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_unordered_set.cpp`
- Purpose: conformance coverage for `oneapi::tbb::concurrent_unordered_set` and `concurrent_unordered_multiset`, validating API surface, allocator/member types, heterogeneous lookup, CTAD, node handling, merge, comparisons, move support, and concurrent behavior.
- Important symbols/config: `AllowMultimapping` specializes shared test behavior for multiset; `Allocator` aliases `LocalCountingAllocator`; `CusetTraits`/`CumultisetTraits` adapt generic move/allocator tests; `test_member_types` and `test_deduction_guides` are compile-time heavy and gated by `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`.
- Dependencies/integration: relies almost entirely on shared conformance helpers from `common/concurrent_unordered_common.h`, `common/utils.h`, allocator/move-test infrastructure, and `oneapi/tbb/concurrent_unordered_set.h`; this file is effectively the set/multiset binding layer for that generic harness.
- Risks/study notes: behavior assertions are mostly delegated, so understanding failures requires following shared helpers; transparent lookup expectations depend on `hasher_with_transparent_key_equal`/`transparent_key_equality`; TODO comments note missing implicit deduction guides for copy/move-plus-allocator constructors.
