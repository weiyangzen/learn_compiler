# Research: sources/lttng-tools/src/common/format.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/format.hpp`
- Purpose: centralizes `fmt`-based formatting utilities and project-specific formatters.
- Important symbols/config: `fmt::formatter` specializations for `std::type_info`, `nonstd::optional<T>`, and `std::chrono::nanoseconds`; wrappers `lttng::format()` and `lttng::print()` catch `fmt::format_error`.
- Dependencies/integration/risks: depends on vendored `fmt`, `optional`, and a malloc-aware unique wrapper for demangling. Integration role is cross-cutting utility code. Study note: formatting failures are converted to printable fallback strings instead of propagating exceptions.
