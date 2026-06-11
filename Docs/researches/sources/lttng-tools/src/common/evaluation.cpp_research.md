# Research: sources/lttng-tools/src/common/evaluation.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/evaluation.cpp`
- Purpose: base dispatch layer for serializing/deserializing `lttng_evaluation` objects associated with conditions.
- Important symbols: `lttng_evaluation_init`, `serialize`, `create_from_payload`, `get_type`, `destroy`; type dispatch covers buffer-usage, session-consumed-size, session-rotation, and event-rule-matches evaluations.
- Dependencies/integration/risks: depends on condition/evaluation subtype internals and payload views; deserialization trusts the accompanying `condition` for event-rule-matches and asserts type consistency, so caller pairing of condition and payload matters.
