# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/ContextInfoManager.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/ContextInfoManager.java`
Singleton registry for `IContextInfoRetriever` instances plus JNI-side provider references, loading `liblttng-ust-context-jni.so` on first use. It integrates Java application context providers with native UST through `LttngContextApi.registerProvider("$app." + retrieverName)`; risk/study note: synchronization keeps `ConcurrentHashMap` and `HashMap` in sync, but listener code must respect name validation and explicit unregistering.
