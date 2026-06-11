# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLog4j2Agent.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLog4j2Agent.java`
Shared agent implementation used for both native LOG4J2 and log4j1-compat domains. It walks `LoggerContext`s via `Log4jContextFactory`/`ContextSelector` and reports loggers whose appender chain includes `LttngLogAppender`; risk/study note: custom `LoggerContextFactory` implementations are explicitly unsupported and only log an error.
