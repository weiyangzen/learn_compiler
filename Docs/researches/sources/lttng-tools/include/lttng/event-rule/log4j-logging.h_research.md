# Research: sources/lttng-tools/include/lttng/event-rule/log4j-logging.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/log4j-logging.h`
Purpose: public API for Log4j 1.x event rules. Important symbols: constructor and get/set APIs for name pattern, filter, and log-level rule. Dependencies: base event-rule API, `event.h`, log-level-rule API. Integration role: user-facing Java logging matcher for Log4j 1.x agent instrumentation. Risks/study notes: API mirrors JUL closely, which is useful for comparing agent-domain semantics; default unset values map to wildcard/any/true behavior.
