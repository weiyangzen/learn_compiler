# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondDisableEventCommand.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondDisableEventCommand.java`
Parses a disable-event command payload into `eventName` and forwards it through `ILttngTcpClientListener.eventDisabled()`. Key integration points are `SessiondCommand`, `LttngAgentResponse`, and the protocol charset inherited from the base class; risk/study note: `ByteBuffer` endianness is set but unused, and `trim()` removes surrounding whitespace as well as padding/NULs.
