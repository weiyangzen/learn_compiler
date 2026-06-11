# Research: sources/perfetto/src/tracing/ipc/service/consumer_ipc_service.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/consumer_ipc_service.h`
- Purpose: declaration of the consumer-side IPC proxy service and its per-client `RemoteConsumer` bridge object.
- Important symbols: `RemoteConsumer` implements `Consumer` callbacks from core service; pending async response lists use `std::list` specifically to keep iterators stable for callbacks.
- Dependencies/integration: inherits generated `protos::gen::ConsumerPort`; owns `TracingService*` plus a `map<ClientID, unique_ptr<RemoteConsumer>>`; uses `base::WeakPtrFactory` for async callback safety.
- Risks/study notes: header documents the transport split clearly: core service is transport-agnostic, `ConsumerIPCService` only converts between IPC and endpoint callbacks.
