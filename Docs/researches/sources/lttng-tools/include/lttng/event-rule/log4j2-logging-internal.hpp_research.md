# Research: sources/lttng-tools/include/lttng/event-rule/log4j2-logging-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/log4j2-logging-internal.hpp`
Purpose: internal representation for Log4j 2.x logging event rules. Important symbols: same shape as JUL/Log4j1, but `LTTNG_LOG4J2_EVENT_RULE_AT_LEAST_AS_SEVERE_AS_OP` is `"<="`, reflecting reversed numeric severity ordering in Log4j2. Dependencies: event-rule core, `event.h`, log-level-rule internals, payload helpers. Integration role: agent-domain specialization for Log4j2 with backend-specific severity semantics baked into internal filtering. Risks/study notes: the operator difference versus JUL/Log4j1 is easy to miss and can invert matching if reused incorrectly.
