# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/Makefile.am`
Builds the shared Java agent common jar and optionally generates the JNI header for `LttngContextApi` using either `javac -h` or `javah`. The source list shows the common agent is responsible for protocol parsing, context handling, filters, sessions, and utilities; JNI output lands in `../../jni/common`, so this Makefile is the Java/native bridge boundary.
