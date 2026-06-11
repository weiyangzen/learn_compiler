# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLog4jAgent.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLog4jAgent.java`
Log4j 1.x `AbstractLttngAgent` implementation that enumerates current loggers and reports those reachable via an `LttngLogAppender` in the category ancestry. Its integration role is event listing for sessiond in the LOG4J domain; study note: only currently-instantiated loggers from `LogManager.getCurrentLoggers()` are considered.
