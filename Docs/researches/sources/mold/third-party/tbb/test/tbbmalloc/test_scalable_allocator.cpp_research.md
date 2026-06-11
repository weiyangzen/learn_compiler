# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_scalable_allocator.cpp

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_scalable_allocator.cpp`
- Purpose: validates the STL allocator-facing API: `tbb::scalable_allocator`, `tbb::memory_pool`, `tbb::fixed_pool`, `tbb::memory_pool_allocator`, and optional `std::pmr` integration.
- Important symbols/config: `__TBB_EXTRA_DEBUG`, `TBB_PREVIEW_MEMORY_POOL`, `HARNESS_TBBMALLOC_THREAD_SHUTDOWN`; custom helper allocators `MinimalAllocator` and `NullAllocator`; test helpers from `allocator_test_common.h` and `allocator_stl_test_common.h`.
- Dependencies/integration: exercises allocator requirements (concept/comparison/exceptions/thread safety/STL compatibility) via common harnesses, and also tests nested pools where one pool allocator backs another.
- Risks: heavily depends on generic harness behavior from included test-common headers, so local intent is partly abstracted away. Exception vs non-exception configurations take different paths for fixed pools.
- Study notes: this is the main conformance file for the C++ allocator layer. `TestSmallFixedSizePool` and `TestZeroSpaceMemoryPool` define practical behavior for undersized or unusable pools.
