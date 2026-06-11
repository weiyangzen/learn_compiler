# Research: sources/lttng-tools/src/common/ini-config/ini.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/ini-config/ini.cpp`
- Purpose: vendored `inih` parser implementation adapted to project conventions.
- Important symbols/config: helpers `rstrip`, `lskip`, `find_char_or_comment`, `strncpy0`; public `ini_parse_file` and `ini_parse`. Supports BOMs and multiline values via compile-time macros.
- Dependencies/integration/risks: this is generic parsing infrastructure used by `ini-config.cpp`. Study note: comments beginning with `;` are always supported, while `#` is only treated as a comment at line start.
