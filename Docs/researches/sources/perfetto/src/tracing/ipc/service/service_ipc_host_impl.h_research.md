# Research: sources/perfetto/src/tracing/ipc/service/service_ipc_host_impl.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/service_ipc_host_impl.h`
- Purpose: declaration of the IPC host implementation for the tracing service.
- Important symbols: `Start()` takes multiple producer sockets plus one consumer socket; `DoStart()` and `Shutdown()` manage internal lifecycle; stores `vector<unique_ptr<ipc::Host>>` for producer ports.
- Dependencies/integration: derives from public `ServiceIPCHost` API in `perfetto/ext/tracing/ipc/service_ipc_host.h`.
- Risks/study notes: comments clarify this class is transport/bootstrap glue only; core IPC business logic lives in producer/consumer service adapters.
