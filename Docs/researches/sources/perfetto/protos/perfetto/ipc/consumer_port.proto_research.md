# Research: sources/perfetto/protos/perfetto/ipc/consumer_port.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/ipc/consumer_port.proto`
Defines the consumer-side tracing service RPC surface: session lifecycle, reading buffers, flushes, detach/attach, stats, observability, service-state queries, capabilities, bugreport save, and clone session. It imports common service-state/stats/capability protos plus `trace_config.proto`, making it the main client control protocol. Main risks are streaming semantics (`ReadBuffers`, `ObserveEvents`, `QueryServiceState`), version-gated methods, and complex session-cloning/file-output edge cases that must stay wire-compatible.
