# Research: sources/perfetto/src/tracing/ipc/producer/relay_ipc_client.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/producer/relay_ipc_client.cc`
- Purpose: IPC client used by the relay service to talk to the remote tracing service relay port.
- Important symbols:
  - `RelayIPCClient::EventListener`: callback interface for sync-clock responses and service connect/disconnect.
  - Constructor: creates IPC client and binds `RelayPortProxy`.
  - `OnConnect` / `OnDisconnect`: notify listener, maintain `connected_`.
  - `InitRelay(...)`: sends init request; on failure, only disconnect notification is propagated.
  - `SyncClock(...)`: if disconnected, posts an async disconnect callback; otherwise sends request and forwards response to listener.
- Dependencies:
  - IPC client/proxy, weak pointers, task runner, generated `relay_port.ipc.h`.
- Integration role:
  - Separate from ordinary producer IPC: this is specifically for relay-service coordination, especially clock sync.
- Risks:
  - `SyncClock` has an explicit asynchronous failure fallback when already disconnected, so listener code must tolerate disconnect callbacks arriving via posted task.
  - API is small but entirely callback-driven; listener lifetime is mediated by `WeakPtr`.
- Study notes:
  - This file is intentionally narrow. Its main value is showing how relay transport plugs into the same IPC substrate with a different proxy/service.
