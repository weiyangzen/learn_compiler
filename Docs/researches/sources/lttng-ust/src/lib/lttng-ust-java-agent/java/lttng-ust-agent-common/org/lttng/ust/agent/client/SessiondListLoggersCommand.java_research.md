# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondListLoggersCommand.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/SessiondListLoggersCommand.java`
Implements the “list registered loggers/events” request by pulling `agent.listAvailableEvents()` and serializing a response header plus NUL-terminated strings. Important ABI details are big-endian header fields and `SIZE = 12`; risk/study note: payload sizing depends on charset byte length, so any charset mismatch with the peer breaks framing.
