# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/LttngTcpSessiondClient.java

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/client/LttngTcpSessiondClient.java`
Implements the Java agent’s TCP control loop: discover port files, connect to root/user sessiond, register `(domain,pid,protocol version)`, then read command headers/payloads and dispatch to `SessiondCommand` handlers. Key dependencies are `CountDownLatch` for registration readiness, port-file conventions (`/var/run/lttng/agent.port`, `~/.lttng/agent.port`, `LTTNG_UST_APP_PATH`), and big-endian socket framing. Risks: reconnect is open-ended, command handling assumes payload sizes fit Java arrays, and protocol compatibility is pinned to major/minor `2.0`.
