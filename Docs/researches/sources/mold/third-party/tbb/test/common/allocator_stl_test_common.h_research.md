# Research: sources/mold/third-party/tbb/test/common/allocator_stl_test_common.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/test/common/allocator_stl_test_common.h`
Purpose: reusable STL-compatibility tests for allocator types. Important symbols: `TestSequence`, `TestSet`, `TestMap`, `MoveOperationTracker`, and `TestAllocatorWithSTL`. Dependencies: `common/test.h`, standard containers, and allocator traits/rebind behavior. Integration role: validates that TBB allocators satisfy practical STL container expectations, including move-only element behavior and legacy MSVC quirks. Risks/study notes: coverage is behavioral rather than exhaustive; special branches preserve support for old Microsoft allocator semantics that are outside standard guarantees.
