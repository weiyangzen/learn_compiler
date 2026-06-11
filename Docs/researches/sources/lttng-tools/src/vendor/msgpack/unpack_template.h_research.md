# Research: sources/lttng-tools/src/vendor/msgpack/unpack_template.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/unpack_template.h`
- Purpose: macro-parameterized MessagePack parser/state machine used by `unpack.c`.
- Important symbols/config: defines stack/context structs, `_init`, `_data`, and `_execute`; uses macro helpers like `push_simple_value`, `again_fixed_trail`, `start_container`, and dispatches on MessagePack byte classes to build nested objects incrementally.
- Dependencies/integration/risk: depends on callbacks/macros supplied by the includer plus `_msgpack_load*`; this is binary-format-critical parsing logic. Risks are macro-heavy control flow, fixed embedded stack depth, and many fallthrough/goto paths that are efficient but harder to audit.
