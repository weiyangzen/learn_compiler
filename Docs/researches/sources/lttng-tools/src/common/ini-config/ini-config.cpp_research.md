# Research: sources/lttng-tools/src/common/ini-config/ini-config.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/ini-config/ini-config.cpp`
- Purpose: provides higher-level daemon config loading over the generic INI parser.
- Important symbols/config: exported boolean strings (`yes/true/on/no/false/off`), `config_get_section_entries`, `config_parse_value`, and internal section filter callback.
- Dependencies/integration/risks: reads system config, then user-home config, then optional override path, invoking a user callback for matching entries. `config_parse_value` accepts unsigned integers or booleans only; because it returns `int`, very large `strtoul` values may truncate.
