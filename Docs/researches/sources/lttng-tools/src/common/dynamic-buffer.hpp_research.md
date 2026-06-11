# Research: sources/lttng-tools/src/common/dynamic-buffer.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/dynamic-buffer.hpp`
- Purpose: C API for mutable byte buffers used as payload/building blocks.
- Important symbols: `struct lttng_dynamic_buffer { char *data; size_t size; size_t _capacity; }` and mutator/query declarations.
- Dependencies/integration/risks: header documents key semantics: size is used length, capacity is internal-only, set-size zeroes newly acquired bytes, set-capacity is only a hint/optimization and cannot shrink below current size.
