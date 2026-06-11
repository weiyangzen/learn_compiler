# Research: sources/lttng-tools/src/bin/lttng-sessiond/agent-thread.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-thread.cpp`
- Purpose: runs the sessiond thread that accepts agent registrations over TCP, updates configuration for newly registered apps, and tracks enablement state.
- Important symbols: `init_tcp_socket()` binds within configured port range and degrades by disabling agent support instead of aborting sessiond; `accept_agent_connection()` validates registration message length and protocol version; `thread_agent_management()` polls the quit pipe, registration socket, and registered agent sockets, creates `agent_app` objects, updates them under the session list lock, sends registration completion, and destroys apps on hangup.
- Dependencies: session list/orchestrator APIs, agent management API, TCP socket abstraction `lttcomm_sock`, poll helpers, atomic state, configuration globals like `the_config.agent_tcp_port`.
- Integration role: this is the network-facing control plane for Java/Python logging agents, bridging external app registrations into per-session/per-trigger agent state.
- Risks: agent support silently disables itself when all configured ports are unavailable; registration trusts a fixed protocol major/minor match; update of registered applications touches all sessions and trigger agents while holding the session list lock, so latency here affects global control operations.
- Study notes: readiness signaling via semaphore and `agent_tracing_enabled` is important because client commands query agent availability very early.
