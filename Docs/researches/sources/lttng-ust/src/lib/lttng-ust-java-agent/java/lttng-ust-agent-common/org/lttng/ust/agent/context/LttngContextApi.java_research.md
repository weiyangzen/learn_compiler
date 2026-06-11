# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/LttngContextApi.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/LttngContextApi.java`
Declares the JNI boundary for registering and unregistering UST context providers from Java. It exists solely to pair with generated JNI headers and `lttng_ust_context.c`; risk/study note: returned `long` is a native pointer token and must only be reused for `unregisterProvider`.
