# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/Makefile.am`
Top-level JNI subdir selection for Java-agent native code. The build is feature-gated by `ENABLE_JAVA_AGENT_WITH_JUL` and `ENABLE_JAVA_AGENT_WITH_LOG4J_COMMON`; study note: `common` is always built because context support underpins the Java agents.
