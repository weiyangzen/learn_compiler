# Research: sources/lttng-tools/src/common/filter/filter-symbols.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-symbols.hpp`
- Purpose: prefixes flex/bison-generated lexer/parser symbols with `lttng_filter_...` names to avoid symbol collisions.
- Important symbols/config: a large macro remap set for scanner lifecycle, buffer switching, allocation, getters/setters, and `yylex_init`.
- Dependencies/integration/risks: intended for generated parser/lexer compilation units. Ordering matters with generated code includes; misuse would silently rename the wrong API surface.
