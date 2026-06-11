# Research: sources/lttng-tools/include/lttng/event-rule/python-logging-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/python-logging-internal.hpp`
Purpose: internal representation and payload format for Python logging event rules. Important symbols: pattern, user filter, log-level rule, synthesized internal filter+bytecode, comm struct, payload constructor. Dependencies: event-rule core, `event.h`, log-level-rule internals, payload helpers. Integration role: agent-domain specialization for Python logging, structurally matching the Java logging rule families. Risks/study notes: like other agent rules, internal filtering may differ from the user-provided filter string after augmentation.
