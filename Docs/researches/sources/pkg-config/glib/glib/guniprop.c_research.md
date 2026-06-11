# Research: sources/pkg-config/glib/glib/guniprop.c

Source group: `group-007626-c5d6a96fc4d1`
Grouped report: `Docs/researches/groups/group-007626-c5d6a96fc4d1_research.md`

## `sources/pkg-config/glib/glib/guniprop.c`
- Purpose: core Unicode property and case-mapping implementation for GLib. It exposes classification (`g_unichar_is*`), case conversion (`g_unichar_to*`, `g_utf8_strup/down/casefold`), width checks, script lookup, and ISO 15924 script-code conversion.
- Important symbols/configuration: heavy macro layer over generated tables (`ATTR_TABLE`, `ATTTABLE`, `TYPE`, `IS*` helpers) to decode Unicode category and attribute data from `gunichartables.h`; special-case handling uses `special_case_table`, `title_table`, `casefold_table`, mirroring via `GLIB_GET_MIRRORING()`, script lookup via `g_script_easy_table`/`g_script_table`.
- Dependencies: relies on UTF-8 primitives such as `g_utf8_get_char()`, `g_unichar_to_utf8()`, decomposition and combining-class helpers, locale detection via `setlocale()` or `g_win32_getlocale()`, and generated Unicode metadata headers. `g_utf8_strup/down()` allocate with `g_malloc()` after a size-counting pass.
- Integration role: this is the semantic layer above raw UTF-8 decoding. `gutf8.c` provides byte/character mechanics; this file provides Unicode-aware meaning, locale-sensitive casing, terminal-width heuristics, and script metadata used by higher text, collation, and UI code.
- Risks: tables are version-bound and comments explicitly say width tables were last updated for Unicode 6.0, so behavior can lag newer Unicode; `g_unichar_isxdigit()` accepts any `G_UNICODE_DECIMAL_NUMBER`, not just ASCII/Latin hex digits; locale-sensitive casing contains handwritten Turkic/Lithuanian/Greek sigma logic with edge-case comments admitting simplifications.
- Study notes: trace `TYPE(c)` first, then special-case paths in `real_toupper()`/`real_tolower()`; distinguish single-codepoint case APIs from string case APIs that may expand into multiple codepoints; `g_unichar_iswide()` and `_cjk()` are interval-search based, not table-based.
