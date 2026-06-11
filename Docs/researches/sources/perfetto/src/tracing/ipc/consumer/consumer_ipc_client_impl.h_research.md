# Research: sources/perfetto/src/tracing/ipc/consumer/consumer_ipc_client_impl.h

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/consumer/consumer_ipc_client_impl.h`
- Purpose: declaration of the IPC consumer endpoint adapter.
- Important symbols/configuration:
  - Inherits both `TracingService::ConsumerEndpoint` and `ipc::ServiceProxy::EventListener`.
  - `PendingQueryServiceRequest` / `PendingQueryServiceRequests`: stable-iterator container for in-flight multi-part service-state queries.
  - State fields: raw `Consumer*`, `ipc_channel_`, `ConsumerPortProxy`, `connected_`, pending query list, `partial_packet_`, `WeakPtrFactory`.
- Dependencies:
  - IPC client/service-proxy headers, tracing service interfaces, `TracePacket`, generated `consumer_port.ipc.h`, scoped FD and weak-ptr utilities.
- Integration role:
  - Defines the transport-facing contract used by the muxer and higher-level consumer API.
- Risks:
  - Header comments highlight destruction-order sensitivity; `consumer_` is raw and assumed to outlive the endpoint.
  - `partial_packet_` means `ReadBuffers` responses are stateful across IPC messages.
- Study notes:
  - Read this before the `.cc` if you want the concise picture of in-flight state and ownership expectations.
