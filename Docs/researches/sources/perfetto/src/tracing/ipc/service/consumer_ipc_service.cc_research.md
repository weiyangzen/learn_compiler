# Research: sources/perfetto/src/tracing/ipc/service/consumer_ipc_service.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/ipc/service/consumer_ipc_service.cc`
- Purpose: IPC-facing adapter for remote consumers; maps each IPC client to a `RemoteConsumer` and forwards `ConsumerPort` RPCs into `TracingService::ConsumerEndpoint`.
- Important symbols: `GetConsumerForCurrentRequest()` lazily connects a consumer using `uid`; `EnableTracing`, `ReadBuffers`, `Flush`, `QueryServiceState`, `QueryCapabilities`, `CloneSession` bridge major consumer APIs; `OnQueryServiceCallback()` chunks oversized `TracingServiceState` replies; `RemoteConsumer::OnTraceData()` chunks large trace packets by slice and uses `last_slice_for_packet` for reassembly.
- Dependencies/integration: relies on IPC client metadata and FD passing (`ipc::Service::client_info()`, `TakeReceivedFD()`), core tracing types (`TraceConfig`, `TracePacket`, `TraceStats`, `TracingServiceState`, `TracingServiceCapabilities`), and async reply wrappers from generated IPC code.
- Risks/study notes: several flows store one deferred response per remote consumer (`enable_tracing_response`, `read_buffers_response`, `attach_response`, etc.), so overlapping requests of the same kind would overwrite earlier handles; chunking logic assumes each `DataSourceDescriptor` and slice can fit within one IPC message; weak-pointer callbacks protect service destruction but make callback ordering worth tracing.
