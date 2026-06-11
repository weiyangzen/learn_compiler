# Research: sources/lttng-tools/include/lttng/event-rule/log4j2-logging.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/log4j2-logging.h`
Purpose: public API for Log4j2 event rules. Important symbols: constructor plus name-pattern/filter/log-level get/set functions. Dependencies: base event-rule API, `event.h`, log-level-rule API. Integration role: user-facing configuration surface for Log4j2 logging statement matching. Risks/study notes: one precondition comment references `expression` instead of `filter_expr`, a doc inconsistency; behavior still follows the same unset/default patterns as sibling logging APIs.
