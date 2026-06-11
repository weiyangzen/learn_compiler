# Research: sources/perfetto/src/tracing/ipc/service/service_ipc_host_impl.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/service_ipc_host_impl.cc`
- Purpose: concrete host bootstrap for tracing IPC service; creates IPC listeners, tracing service instance, and exposes producer/consumer/optional relay IPC services.
- Important symbols: `CreateIpcHost()` normalizes `ListenEndpoint` variants; `ServiceIPCHost::CreateInstance()` constructs `ServiceIPCHostImpl`; `DoStart()` creates OS-specific shared memory factory, service instance, sets producer socket send timeout to `10 ms`, and exposes services.
- Dependencies/integration: binds `TracingService`, `ipc::Host`, `ProducerIPCService`, `ConsumerIPCService`, `RelayIPCService`, platform shared-memory implementations, and `TracingService::InitOpts`.
- Risks/study notes: startup fails if any producer or consumer port is null; producers intentionally get shorter blocking send timeouts than consumers because producer backpressure is treated as a disconnect condition.
