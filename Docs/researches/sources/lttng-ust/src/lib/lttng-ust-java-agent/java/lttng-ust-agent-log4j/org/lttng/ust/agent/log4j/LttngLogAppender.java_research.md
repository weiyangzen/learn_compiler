# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLogAppender.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j/org/lttng/ust/agent/log4j/LttngLogAppender.java`
AppenderSkeleton-based bridge from Log4j 1.x events to UST. It loads JNI libraries, registers with the shared agent, converts `LocationInformation` line numbers, serializes app contexts, and calls `tracepointWithContext`; risk/study note: invalid line numbers collapse to `-1`, and per-event source lookup/context serialization are on the hot path.
