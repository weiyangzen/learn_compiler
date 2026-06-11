# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondEnableEventCommand.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondEnableEventCommand.java`
Decodes enable-event protocol state: `logLevel`, `logLevelType`, fixed-width 256-byte `eventName`, and a trailing filter string, then constructs an `EventRule`. It bridges sessiond commands to the session/filter model via `LogLevelSelector` and `EventRule`; risk/study note: event names are protocol-width sensitive and `trim()` can collapse intentional trailing spaces.
