# Research: sources/lttng-tools/src/common/futex.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/futex.hpp`
- Purpose: declares the futex helper API.
- Important symbols/config: four function prototypes over `int32_t *`.
- Dependencies/integration/risks: tiny interface; semantics live in the `.cpp` comments and must be understood by callers.
