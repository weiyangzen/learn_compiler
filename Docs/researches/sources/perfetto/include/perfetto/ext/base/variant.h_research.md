# Research: sources/perfetto/include/perfetto/ext/base/variant.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/variant.h`
Purpose: convenience helpers around `std::variant` for compile-time type index lookup and DCHECK-backed fast access. Important symbols: `variant_index<VariantType, T>()` and `unchecked_get<T>(variant)`. Integration role: improves ergonomics when variant alternatives are unique and callers already know the active type. Risks/study: `unchecked_get` is only checked in DCHECK builds; wrong-type access is UB in release.
