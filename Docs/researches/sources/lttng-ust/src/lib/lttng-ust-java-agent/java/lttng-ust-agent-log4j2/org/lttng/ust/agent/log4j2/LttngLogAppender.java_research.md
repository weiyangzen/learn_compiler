# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLogAppender.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLogAppender.java`
Log4j 2 plugin appender that loads JNI, chooses agent domain (`LOG4J` or `LOG4J2`), registers itself, and emits tracepoints with optional log4j1 level compatibility. Important integration points are `@Plugin`, `@PluginFactory`, `Property.EMPTY_ARRAY`, and `ContextInfoSerializer`; risk/study note: plugin configuration errors are reported through Log4j status logging and result in a null appender, which can silently disable tracing if configs are not validated.
