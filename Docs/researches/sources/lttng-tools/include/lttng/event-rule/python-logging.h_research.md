# Research: sources/lttng-tools/include/lttng/event-rule/python-logging.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/python-logging.h`
Purpose: public API for Python logging event rules. Important symbols: constructor and get/set APIs for logger-name pattern, filter, and log-level rule. Dependencies: base event-rule API, `event.h`, log-level-rule API. Integration role: user-facing instrumentation matcher for Python logging statements. Risks/study notes: doc comments again use `expression` in some preconditions, indicating small documentation drift; semantics otherwise mirror JUL/Log4j APIs.
