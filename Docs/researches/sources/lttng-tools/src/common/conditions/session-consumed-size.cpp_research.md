# Research: sources/lttng-tools/src/common/conditions/session-consumed-size.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/conditions/session-consumed-size.cpp`
- Purpose: implements session-consumed-size trigger conditions/evaluations.
- Important symbols: `lttng_condition_session_consumed_size_*`, `init_condition_from_payload`, `lttng_evaluation_session_consumed_size_*`, `IS_CONSUMED_SIZE_CONDITION`.
- Dependencies/integration: same generic condition framework pattern as other subtypes; uses session-name validation, payload serialization, and MI output.
- Risks/study notes: only threshold-in-bytes mode exists here; validation requires both session name and threshold; deserialization checks header size, name length bound, view validity, and NUL termination.
