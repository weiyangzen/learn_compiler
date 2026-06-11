# Research: sources/lttng-tools/include/lttng/event-rule/jul-logging-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/jul-logging-internal.hpp`
Purpose: internal representation and payload format for JUL logging event rules. Important symbols: struct fields for name pattern, user filter, log-level rule, and synthesized internal filter/bytecode; packed comm struct with lengths for those components; payload constructor. Dependencies: common optional/payload-view, event-rule core internals, public JUL header, `event.h`, log-level-rule internals. Integration role: agent-domain specialization of the generic event-rule framework for Java Util Logging. Risks/study notes: `LTTNG_JUL_EVENT_RULE_AT_LEAST_AS_SEVERE_AS_OP` is `">="`, documenting JUL severity ordering assumptions that differ from some other logging backends.
