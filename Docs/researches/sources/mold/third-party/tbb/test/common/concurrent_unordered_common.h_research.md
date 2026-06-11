# Research: sources/mold/third-party/tbb/test/common/concurrent_unordered_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concurrent_unordered_common.h`
- Purpose: unordered-container extension layer atop `concurrent_associative_common.h`, adding bucket/rehash/load-factor behavior, unordered constructors, heterogeneous lookup via transparent hash/equality, and equality-only comparison tests.
- Important symbols: `__TBB_UNORDERED_TEST`, `degenerate_hash`, `test_unordered_methods`, `UnorderedMoveTraitsBase`, `CustomExamine`, `transparent_key_equality`, `hasher_with_transparent_key_equal`, and `test_reserve_regression`.
- Dependencies/integration: includes `test.h`, `concurrent_associative_common.h`, and `test_comparisons.h`; this is the shared harness for `concurrent_unordered_*` container families.
- Risks/study notes: `CheckNoAllocations` is active here and depends on counting allocators exposing `items_allocated/items_freed`. Bucket inspections use TBB-specific `unsafe_bucket*` APIs, so this file is tightly coupled to the container’s internal bucket interface rather than just standard unordered-container semantics.
