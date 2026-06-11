# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_containers_helpers.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_containers_helpers.h`
- Purpose: small type-trait utilities for containers, especially transparent lookup and iterator detection.
- Important symbols: `comp_is_transparent`, `has_transparent_key_equal`, `is_iterator_impl`, `is_input_iterator`, and C++17 variable template `is_input_iterator_v`.
- Behavior: `has_transparent_key_equal` validates a hasher-provided `transparent_key_equal` and enforces that `KeyEqual` matches either `std::equal_to<Key>` or the transparent type.
- Dependencies: `_template_helpers.h`, `_allocator_traits.h`, `<type_traits>`, `<memory>`, `<functional>`.
- Integration role: used by concurrent ordered/unordered containers to enable heterogeneous lookup and deduction-guide SFINAE.
- Risks: transparent-lookup support is strict; mismatched `KeyEqual`/hasher contracts trigger `static_assert`.
- Study notes: this is small but explains the `is_transparent`-based overload sets seen in the container headers.
