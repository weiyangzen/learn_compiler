# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/session/LogLevelSelector.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/session/LogLevelSelector.java`
Encodes protocol log-level semantics through `LogLevelType` and `matches(int targetLogLevel)`. This is the shared rule logic used by event enabling/filtering across Java agents; risk/study note: invalid protocol integers throw immediately via `fromValue()`.
