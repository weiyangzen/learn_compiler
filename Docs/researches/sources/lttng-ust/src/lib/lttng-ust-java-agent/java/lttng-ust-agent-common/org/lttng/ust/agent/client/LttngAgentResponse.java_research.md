# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/LttngAgentResponse.java

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/LttngAgentResponse.java`
Base response type for agent-to-sessiond replies, serialized as a big-endian 32-bit return code. Important details are the built-in success/failure singletons and `ReturnCode` enum values; wire format is intentionally tiny and fixed-size.
