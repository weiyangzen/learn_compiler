# Research: sources/lttng-tools/src/common/dynamic-array.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/dynamic-array.hpp`
- Purpose: public API and inline accessors for `lttng_dynamic_array` and `lttng_dynamic_pointer_array`.
- Important symbols: structs holding `lttng_dynamic_buffer`, element size, count, destructor; inline getters, pointer steal/add helpers, and removal/reset/clear declarations.
- Dependencies/integration/risks: relies on assertions instead of defensive bounds checks in element accessors; comments explicitly warn that changing count after external writes can zero data and that memory beyond logical size is invalid even if capacity exists.
