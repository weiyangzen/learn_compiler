# Research: sources/lttng-tools/include/lttng/event-rule/log4j-logging-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/log4j-logging-internal.hpp`
Purpose: internal representation for Log4j 1.x logging event rules. Important symbols: pattern, user filter, log-level rule, synthesized internal filter+bytecode, comm struct, payload constructor, severity operator macro `">="`. Dependencies: event-rule core, `event.h`, log-level-rule internals, payload utilities. Integration role: agent-domain specialization parallel to JUL, but for Log4j 1.x. Risks/study notes: internal filter may inject logger-name/log-level constraints beyond the user filter, so debugging effective filters requires checking “internal” vs public expressions.
