# Research: sources/mold/third-party/tbb/test/common/containers_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/containers_common.h`
- Purpose: generic container/allocator-traits test helpers shared across container families.
- Important symbols: `test_allocator_traits`, `test_allocator_traits_with_non_movable_value_type`, `test_is_always_equal`, `test_allocator_traits_support`, `NonMovableObject`, and exception probe `ThrowOnCopy`.
- Dependencies/integration: depends on `config.h` and `custom_allocators.h`; verifies that custom allocator propagation flags (`POCCA`, `POCMA`, `POCS`, `is_always_equal`) are respected by container copy/move/swap behavior.
- Risks/study notes: this file extends `std::hash`/`std::equal_to` for reference wrappers, weak pointers, and `ThrowOnCopy`, so tests can instantiate hashed containers with otherwise awkward key types. The non-movable-value test specifically assumes move assignment can still work if allocator propagation permits whole-container transfer.
