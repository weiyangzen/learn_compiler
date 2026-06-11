# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondEnableAppContextCommand.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondEnableAppContextCommand.java`
Parses two protocol strings, `retrieverName` then `contextName`, validates both, and calls `agent.appContextEnabled(...)`. It depends on `SessiondCommand.readNextString()` and the listener contract; risk/study note: invalid framing only yields a generic failure response, so protocol debugging must happen below this layer.
