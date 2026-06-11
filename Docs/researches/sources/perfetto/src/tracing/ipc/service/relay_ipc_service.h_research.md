# Research: sources/perfetto/src/tracing/ipc/service/relay_ipc_service.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/relay_ipc_service.h`
- Purpose: declaration of the relay IPC service and its relay-endpoint registry.
- Important symbols: `relay_endpoints_` is a `FlatHashMap<ClientID, unique_ptr<RelayEndpoint>>`; `ClockSnapshotRecords` is declared but unused in the visible implementation.
- Dependencies/integration: inherits generated `RelayPort`; keeps `TracingService*` and `WeakPtrFactory`.
- Risks/study notes: unused snapshot-record structure suggests either planned expansion or logic handled elsewhere; current visible implementation is intentionally thin.
