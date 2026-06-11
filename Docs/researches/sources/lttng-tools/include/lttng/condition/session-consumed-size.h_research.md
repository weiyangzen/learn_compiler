# Research: sources/lttng-tools/include/lttng/condition/session-consumed-size.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/condition/session-consumed-size.h`
Purpose: public API for a trigger that fires when a recording session’s total consumed tracing data exceeds a threshold. Important symbols: create/get/set for threshold and session name, plus evaluation accessor for captured consumed size. Dependencies: generic condition/evaluation headers and exported symbol machinery. Integration role: user-facing configuration surface for monitoring session storage growth; the internal header supplies serialization/storage details. Risks/study notes: freshly created conditions are explicitly incomplete until both session name and threshold are set; getters distinguish unset from invalid, so callers need to propagate `UNSET` properly.
