# Research: sources/perfetto/ui/src/trace_processor/http_rpc_engine.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/http_rpc_engine.ts`
- Purpose: Concrete `EngineBase` implementation that talks to external `trace_processor_shell --httpd` via WebSocket plus HTTP status probing.
- Important symbols/config: `HttpRpcEngine`, `HttpRpcState`, static `rpcPort = '9001'`, reconnect logic on close code `1006`, queued Blob processing, `checkConnection()` with `RPC_CONNECT_TIMEOUT_MS = 2000`.
- Dependencies/integration/risk: Depends on browser `WebSocket`, `fetchWithTimeout`, protobuf `StatusResult.decode`, and `EngineBase` response handling. Risks include fail-fast behavior on most WebSocket errors, serialized blob queue processing, and host hardcoding to `127.0.0.1`.
