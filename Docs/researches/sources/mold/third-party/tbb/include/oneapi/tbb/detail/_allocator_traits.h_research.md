# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_allocator_traits.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_allocator_traits.h`
- Purpose: wraps `std::allocator_traits` with compatibility shims and helper functions for allocator propagation rules.
- Important symbols: `allocator_traits<Allocator>` adds `is_always_equal` fallback for pre-C++17 and `rebind_traits<T>`. Helper functions `copy_assign_allocators`, `move_assign_allocators`, and `swap_allocators` dispatch on `propagate_on_container_*`.
- Configuration: `is_always_equal_detector` is compiled only when `__TBB_CPP17_ALLOCATOR_IS_ALWAYS_EQUAL_PRESENT` is absent.
- Dependencies: `_config.h`, `_template_helpers.h`, `<memory>`, `<type_traits>`.
- Integration role: central glue for all container move/copy/swap behaviors, especially when allocator equality determines whether nodes/segments can be stolen.
- Risks: container correctness during move/swap often hinges on these traits; wrong allocator propagation assumptions can cause deallocation mismatches.
- Study notes: pair this with move/swap code in containers like `_concurrent_unordered_base.h` and `_concurrent_skip_list.h`.
