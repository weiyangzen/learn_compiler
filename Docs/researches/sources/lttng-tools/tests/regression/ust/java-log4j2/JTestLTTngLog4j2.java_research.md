# Research: sources/lttng-tools/tests/regression/ust/java-log4j2/JTestLTTngLog4j2.java

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-log4j2/JTestLTTngLog4j2.java`
- Purpose: Log4j2 test app that emits console-only and agent-routed events.
- Important symbols: uses logger names `console-event-1`, `log4j2-event-1`, and `log4j2-event-2`; optional args enable debug and second-logger events.
- Dependencies/integration: behavior depends on external Log4j2 XML configuration files to bind the custom `Lttng` appender and choose its domain.
- Risks/study notes: unlike JUL/Log4j1, appender wiring is entirely config-driven, so the XML files are part of the functional contract.
