# Research: sources/perfetto/include/perfetto/ext/base/string_view.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/string_view.h`
Purpose: Perfetto’s non-owning string slice type. Important symbols: `StringView`, `kHashable`, substring/find/comparison helpers, case-insensitive comparisons, `Hash()`, ordering operators, and a `std::hash` specialization. Dependencies/integration: hashes via `FnvHasher` and supports implicit conversion from certain Perfetto-compatible types with `kConvertibleToStringView`. Risks/study: it is not null-terminated, borrowed lifetime is entirely external, and Windows/non-Windows case-insensitive paths differ.
