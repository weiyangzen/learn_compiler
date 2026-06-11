# Research: sources/perfetto/include/perfetto/ext/tracing/ipc/service_ipc_host.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/ipc/service_ipc_host.h`
IPC host wrapper combining `TracingService` with listening sockets/hosts. Important types are move-only `ListenEndpoint` (socket name, FD, or prebuilt `ipc::Host`) and `ServiceIPCHost::Start` overloads. Integration role is daemon/bootstrap surface for traced; risk is transport configuration complexity and multiple compatibility overloads retained for downstream users.
