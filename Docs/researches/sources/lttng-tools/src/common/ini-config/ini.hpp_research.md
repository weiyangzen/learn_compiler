# Research: sources/lttng-tools/src/common/ini-config/ini.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/ini-config/ini.hpp`
- Purpose: public header for the vendored INI parser.
- Important symbols/config: callback type `ini_entry_handler`, parse APIs, and configurable macros `INI_ALLOW_MULTILINE`, `INI_ALLOW_BOM`, `INI_USE_STACK`, `INI_MAX_LINE`.
- Dependencies/integration/risks: behavior can change at compile time through those macros; callers need to respect handler lifetime semantics.
