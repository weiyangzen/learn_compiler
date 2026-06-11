# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/session/EventRule.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/session/EventRule.java`
Immutable value object carrying `eventName`, `LogLevelSelector`, and `filterString`, with equality/hash semantics used by filter refcounting. It integrates command parsing with rule management; risk/study note: `toString()` assumes `logLevelSelector` is non-null.
