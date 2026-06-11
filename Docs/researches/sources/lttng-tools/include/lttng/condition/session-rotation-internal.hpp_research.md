# Research: sources/lttng-tools/include/lttng/condition/session-rotation-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/condition/session-rotation-internal.hpp`
Purpose: internal structures and payload helpers for session-rotation trigger conditions/evaluations. Important symbols: condition holds `session_name`; evaluation holds rotation `id` and optional `lttng_trace_archive_location *`; packed comm structs encode session name and a `has_location` flag. Dependencies: internal condition/evaluation bases, payload views, archive location API. Integration role: defines the transport/state model for two related trigger types: rotation ongoing and rotation completed. Risks/study notes: completed evaluations can carry nullable/expired archive locations, so consumers must not assume presence; ownership transfer of `location` into evaluation is explicit and easy to misuse.
