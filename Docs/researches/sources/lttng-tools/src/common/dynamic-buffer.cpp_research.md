# Research: sources/lttng-tools/src/common/dynamic-buffer.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/dynamic-buffer.cpp`
- Purpose: growable byte-buffer implementation with power-of-two capacity growth and zero-fill on size expansion.
- Important symbols: `round_to_power_of_2()`, `lttng_dynamic_buffer_append`, `append_buffer`, `append_view`, `set_size`, `set_capacity`, `reset`, `get_capacity_left`.
- Dependencies/integration/risks: foundational storage used by serializers throughout this subset; uses `realloc` and preserves contents; shrinking size/capacity does not wipe released bytes, and append growth math assumes `_capacity >= size` invariant.
