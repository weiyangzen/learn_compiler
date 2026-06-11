# Research: sources/lttng-tools/src/common/container-wrapper.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/container-wrapper.hpp`
- Generic C++ utility layer that wraps C-style containers/ranges with STL-like iteration.
- Important symbols:
  - `random_access_container_wrapper<...>`: exposes `begin/end/size/operator[]` over a foreign container using a `ContainerOperations` policy.
  - Nested `_iterator` provides random-access-ish iteration over indexes.
  - `dereferenced_mapped_values_view<ContainerType, ElementType>` exposes dereferenced `.second` values from associative containers of owning pointers.
- Dependencies: exception/format helpers, iterator/type traits, macros.
- Integration role:
  - Infrastructure for bridging C container APIs or pointer-owning maps into idiomatic range-based C++ loops elsewhere in the codebase.
- Risks:
  - `_iterator` inherits from deprecated `std::iterator`.
  - Bounds checking only occurs in `operator[]`; iterator dereference assumes valid index.
  - `const_cast` in mutable `operator[]` is intentional but easy to misread.
- Study notes:
  - `ContainerOperations` is the key abstraction point for the random-access wrapper.
  - `dereferenced_mapped_values_view` is simpler and likely lower-risk.
