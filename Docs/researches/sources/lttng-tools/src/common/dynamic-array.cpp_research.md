# Research: sources/lttng-tools/src/common/dynamic-array.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/dynamic-array.cpp`
- Purpose: implementation of a resizable fixed-element array and pointer-array specialization on top of `lttng_dynamic_buffer`.
- Important symbols: `lttng_dynamic_array_init`, `set_count`, `add_element`, `remove_element`, `reset`, `clear`; pointer variants suppress the base destructor temporarily to avoid double-destruction of pointed-to objects.
- Dependencies/integration/risks: generic storage primitive reused by result sets and field-value containers; removal shifts trailing elements with `memmove`; shrink/reset do not scrub old bytes, so sensitive data handling is caller responsibility.
