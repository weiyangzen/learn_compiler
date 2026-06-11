# Research: sources/lttng-tools/include/lttng/condition/session-consumed-size-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/condition/session-consumed-size-internal.hpp`
Purpose: internal representation and wire format for the “session consumed size” trigger condition and evaluation. Important symbols: `lttng_condition_session_consumed_size` stores `consumed_threshold_bytes` plus `session_name`; packed `*_comm` structs define ABI/payload layout; creation/deserialization helpers materialize conditions/evaluations from payloads. Dependencies: internal condition/evaluation bases, payload views, common packing/macros. Integration role: sessiond/client serialization boundary for this trigger type, with a separate evaluation object carrying the consumed-byte measurement. Risks/study notes: serialized layout includes variable-length session name and an explicit “set” bit only in memory, not in the comm struct, so validity likely depends on external protocol rules; packed structs make layout stability important.
