# Research: sources/lttng-tools/include/lttng/event-rule/jul-logging.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/jul-logging.h`
Purpose: public API for JUL logging event rules. Important symbols: constructor plus get/set APIs for logger-name pattern, payload/context filter, and log-level rule. Dependencies: base event-rule API, `event.h` loglevel enums, log-level-rule API. Integration role: user-facing configuration for Java logging instrumentation-point matching. Risks/study notes: unset pattern/filter/log-level are meaningful defaults (`*`, `1`, any log level); filter validity depends on the shared LTTng filter language, not described here.
