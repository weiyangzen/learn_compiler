# Research: sources/perfetto/src/tracing/ipc/producer/relay_ipc_client.h

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/producer/relay_ipc_client.h`
- Purpose: declaration of the relay IPC client.
- Important symbols/configuration:
  - `EventListener` with `OnSyncClockResponse`, `OnServiceConnected`, `OnServiceDisconnected`.
  - `InitRelay` and `SyncClock` public methods.
  - State: weak listener, task runner, `ipc_channel_`, `RelayPortProxy`, `connected_`, thread checker.
- Dependencies:
  - IPC client/service-proxy, tracing service types, generated relay IPC proto proxy.
- Integration role:
  - Defines the lightweight client API used by relay-service code to interact with the tracing service.
- Risks:
  - All observable behavior is via listener callbacks; misuse of listener lifetime or threading would surface here.
- Study notes:
  - This header is a compact overview of the relay path, which is otherwise easy to overlook next to the much larger producer IPC client.
