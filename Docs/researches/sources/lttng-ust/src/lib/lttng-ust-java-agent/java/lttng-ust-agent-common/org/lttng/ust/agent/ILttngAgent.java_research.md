# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/ILttngAgent.java

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/ILttngAgent.java`
Defines the Java agent contract plus `Domain` enum values used on the wire (`JUL=3`, `LOG4J=4`, `LOG4J2=6`). It exposes only domain lookup, handler registration, event-enabled query, and enabled app-context inspection, so most mutating sessiond-driven behavior lives in listener interfaces instead.
