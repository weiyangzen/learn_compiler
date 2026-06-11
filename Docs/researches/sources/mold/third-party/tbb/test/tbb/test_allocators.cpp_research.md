# Research: sources/mold/third-party/tbb/test/tbb/test_allocators.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_allocators.cpp`
Purpose: tests TBB allocators/resources for exception behavior, STL compatibility, broken allocator-traits fallback, and PMR integration. Important symbols/configuration are `TEST_LLVM_COMPILER_PMR_DESTROY_DEPRECATED_BROKEN`, `cache_aligned_allocate/deallocate`, `TestAllocatorWithSTL`, and `tbb::cache_aligned_resource`.
Dependencies/integration: depends on common allocator test headers and public allocator/resource APIs; it also includes compiler/libstdc++ version logic from `tbb/version.h` to suppress a known Intel LLVM deprecation warning case. Risks/study notes: the large-allocation failure test reaches into `tbb::detail::r1`, so it is partly validating reserved/internal entry points; PMR coverage assumes C++17 memory_resource support.
