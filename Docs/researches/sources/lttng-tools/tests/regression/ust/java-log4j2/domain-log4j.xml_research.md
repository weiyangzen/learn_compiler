# Research: sources/lttng-tools/tests/regression/ust/java-log4j2/domain-log4j.xml

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-log4j2/domain-log4j.xml`
- Purpose: Log4j2 configuration routing `log4j2-event-*` loggers to a custom `Lttng` appender configured for domain `LOG4J`.
- Important symbols/configuration: defines `Console` and `Lttng` appenders, binds only specific named loggers to `Lttng`, and sets root level `debug`.
- Dependencies/integration: used with `JTestLTTngLog4j2.java` to test cross-domain routing through the Log4j agent compatibility path.
- Risks/study notes: the logger-name split is intentional: `console-event-1` should stay off the LTTng appender.
