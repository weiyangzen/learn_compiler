# Research: sources/lttng-tools/src/common/conditions/session-rotation.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/conditions/session-rotation.cpp`
- Purpose: shared implementation for session-rotation ongoing/completed conditions and evaluations, including optional archive-location payload for completed rotations.
- Important symbols: `rotation_condition_template`, `rotation_evaluation_template`, `lttng_condition_session_rotation_*`, `lttng_evaluation_session_rotation_*`, `is_rotation_condition/evaluation`.
- Dependencies/integration: depends on generic condition/evaluation framework, session name validation, trace archive location serialization/deserialization, and MI output.
- Risks/study notes: ongoing/completed are differentiated entirely by type field; completed evaluation may carry a refcounted archive location; payload factory logic must stay consistent with location presence flag.
