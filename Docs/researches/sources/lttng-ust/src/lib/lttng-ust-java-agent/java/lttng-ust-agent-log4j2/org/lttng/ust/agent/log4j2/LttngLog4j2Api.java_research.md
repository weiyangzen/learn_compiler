# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLog4j2Api.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/org/lttng/ust/agent/log4j2/LttngLog4j2Api.java`
Single JNI entry for Log4j 2.x trace emission, including serialized contexts and a `log4j1Compat` switch. It exists to let one native path target two tracepoint schemas; study note: compatibility mode is chosen at emission time, not build time.
