# Research: sources/mold/third-party/tbb/test/common/allocator_test_common.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/test/common/allocator_test_common.h`
Purpose: lower-level allocator conformance and stress helpers. Important symbols: `Foo`, `NumberOfFoo`, `TestBrokenAllocator`, `TestAllocatorConcept`, `TestAllocatorExceptions`, `Body`, `TestThreadSafety`, and dispatcher `TestAllocator`. Dependencies: `common/test.h`, `common/utils.h`, allocator traits or legacy `rebind`, and macOS-specific `DisableStderr`. Integration role: exercises allocation/deallocation, object construction/destruction, exception behavior, comparison operators, and simple concurrent usage. Risks/study notes: exception test deallocates `p1` even after failed allocation, so it assumes null deallocation is tolerated; thread-safety test writes raw bytes into allocated storage and is aimed at allocator mechanics rather than object semantics.
