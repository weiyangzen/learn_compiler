# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/IContextInfoRetriever.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/context/IContextInfoRetriever.java`
Minimal application extension point: `retrieveContextInfo(String key)` returns an arbitrary object to be serialized into UST context data. Its integration role is purely API-facing through `ContextInfoManager`; study note: supported runtime types are effectively constrained by `ContextInfoSerializer`.
