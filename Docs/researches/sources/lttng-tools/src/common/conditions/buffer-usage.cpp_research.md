# Research: sources/lttng-tools/src/common/conditions/buffer-usage.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/conditions/buffer-usage.cpp`
- Purpose: implementation of high/low buffer-usage trigger conditions and their evaluations, including validation, serialization, deserialization, equality, MI output, and getters/setters.
- Important symbols: `lttng_condition_buffer_usage_*`, `init_condition_from_payload`, `lttng_evaluation_buffer_usage_*`, `IS_USAGE_CONDITION`.
- Dependencies/integration: plugs into generic condition framework, session-name validation, dynamic payload buffers, MI writer, and payload/buffer-view deserialization.
- Risks/study notes: exactly one threshold mode is allowed (`ratio` xor `bytes`); domain must be explicitly set; deserialization checks NUL termination and name length bounds before populating objects.
