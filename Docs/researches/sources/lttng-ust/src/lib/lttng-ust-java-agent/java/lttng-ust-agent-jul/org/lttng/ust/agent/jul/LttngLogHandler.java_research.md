# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngLogHandler.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngLogHandler.java`
A `java.util.logging.Handler` that loads the JUL and context JNI libraries, registers with the agent, checks `isEventEnabled`, serializes enabled app contexts, and emits tracepoints. Important symbols are `eventCount`, `FORMATTER`, `LttngJulApi.tracepointWithContext(...)`, and the shared-library names; risk/study note: publish-time context serialization runs on the logging path and adds per-record overhead.
