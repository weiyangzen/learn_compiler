# Research: sources/lttng-tools/src/common/error-query.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/error-query.cpp`
- Purpose: full implementation of error-query objects/results: creation, ownership, validation of action paths, payload serialization/deserialization, accessor APIs, and MI XML output.
- Important symbols: polymorphic query structs for trigger/condition/action targets; result structs with currently implemented `COUNTER` subtype; `lttng_error_query_*_create`, `destroy`, `serialize`, `*_create_from_payload`; result-set management via `lttng_dynamic_pointer_array`.
- Dependencies/integration/risks: deeply integrated with trigger/action-path/payload/MI subsystems; payload parsing rigorously checks bounds and NUL-terminated strings; many switches `abort()` on unknown enum/subtype, so protocol/version skew is fatal rather than gracefully ignored.
