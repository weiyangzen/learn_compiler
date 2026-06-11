# Research: sources/lttng-tools/include/lttng/event-rule/kernel-tracepoint.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/kernel-tracepoint.h`
Purpose: public API for kernel tracepoint event rules. Important symbols: constructor, name-pattern get/set, filter get/set. Dependencies: event-rule base and `event.h`. Integration role: primary public matcher for LTTng kernel tracepoints. Risks/study notes: same wildcard/`1` default conventions as other rule families; no exclusions or log-level controls are exposed here.
