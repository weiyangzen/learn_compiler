# Research: sources/lttng-tools/include/lttng/condition/session-rotation.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/condition/session-rotation.h`
Purpose: public trigger/evaluation API for session rotation start and completion events. Important symbols: separate constructors for ongoing/completed conditions, shared session-name getters/setters, evaluation accessors for rotation ID and completion archive location. Dependencies: generic condition/evaluation headers, domain/location types. Integration role: user-visible hook into session rotation lifecycle, especially for automation around archive creation. Risks/study notes: the two condition types share some accessors, so type checks matter; completed-location retrieval is only valid for completed evaluations and may still yield `NULL` if the archive location expired.
