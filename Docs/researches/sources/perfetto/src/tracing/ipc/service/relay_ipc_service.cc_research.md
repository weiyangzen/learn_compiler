# Research: sources/perfetto/src/tracing/ipc/service/relay_ipc_service.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/relay_ipc_service.cc`
- Purpose: IPC service for relay clients, mainly for system-info caching and cross-machine clock synchronization.
- Important symbols: `InitRelay()` replies immediately, then creates/looks up a relay endpoint keyed by `(machine_id, client_id)` and caches serialized system info; `SyncClock()` captures host clock snapshots, converts client clocks from the request, and forwards a `PING` or `UPDATE` sync mode.
- Dependencies/integration: depends on `base::CaptureClockSnapshots()`, IPC client metadata, generated relay IPC messages, and `TracingService::RelayEndpoint`.
- Risks/study notes: requests are acknowledged before core-service work to reduce RTT; relay endpoints are lazily created on both RPCs, so session setup is tolerant of call order.
