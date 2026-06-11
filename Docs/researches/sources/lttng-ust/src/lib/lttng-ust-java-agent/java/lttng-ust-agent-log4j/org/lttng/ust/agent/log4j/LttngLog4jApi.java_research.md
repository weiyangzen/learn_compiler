# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLog4jApi.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLog4jApi.java`
JNI declarations for Log4j 1.x tracepoints, carrying message, source location, timestamp, level, thread, and optional context arrays. It binds the Java appender to `lttng_ust_log4j.c`; study note: the trace schema uses log4j1 integer levels as API-visible values.
