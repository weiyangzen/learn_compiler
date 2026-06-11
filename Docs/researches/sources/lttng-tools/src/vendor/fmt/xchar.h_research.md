# Research: sources/lttng-tools/src/vendor/fmt/xchar.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/fmt/xchar.h`
- Purpose: adds wide/exotic character support to vendored `fmt`, including `wchar_t`, `char16_t`, `char32_t`, optional `char8_t`, wide-format aliases, join helpers, locale-aware formatting, printing, and colored wide-text formatting.
- Important symbols/config: aliases like `wstring_view`, `wformat_context`, `wformat_args`, `wmemory_buffer`; templates route through `detail::format_string_char_t`, `is_exotic_char`, and locale-aware `vformat`/`format_to`; `runtime()` handles dynamic wide format strings.
- Dependencies/integration/risk: depends on `color.h`, `format.h`, `ranges.h`, `<cwchar>`, optional `<locale>`; this is an API bridge layer over core `fmt`, and main risks are template overload complexity, locale facet dependence, and differing support for non-`char` code units across compilers.
