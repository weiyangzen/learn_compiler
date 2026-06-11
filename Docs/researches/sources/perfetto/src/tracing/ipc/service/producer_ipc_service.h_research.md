# Research: sources/perfetto/src/tracing/ipc/service/producer_ipc_service.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/producer_ipc_service.h`
- Purpose: declaration of the producer-side IPC proxy and nested `RemoteProducer` used by tracing service core.
- Important symbols: `RemoteProducer` implements service-to-producer callbacks like `SetupDataSource`, `StartDataSource`, `StopDataSource`, `OnTracingSetup`, `Flush`, and `ClearIncrementalState`; `pending_syncs_` stores deferred sync replies with stable addresses.
- Dependencies/integration: inherits generated `ProducerPort`; owns per-client `ProducerEndpoint`s and a `WeakPtrFactory` for async sync completion.
- Risks/study notes: the header shows the asymmetric design versus consumers: producers need a persistent back-channel (`GetAsyncCommand`) for service-driven commands.
