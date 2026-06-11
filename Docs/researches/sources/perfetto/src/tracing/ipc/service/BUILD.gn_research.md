# Research: sources/perfetto/src/tracing/ipc/service/BUILD.gn

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/service/BUILD.gn`
- Purpose: GN target for service-side IPC host implementations.
- Important configuration:
  - `source_set("service")` includes consumer, producer, and relay IPC service adapters plus `service_ipc_host_impl`.
  - Public deps expose tracing core/IPC headers.
  - Depends on tracing service core, generated IPC protos, and either monolithic or split IPC host library.
- Dependencies:
  - Shared IPC `..:common`, tracing service core, base library, public tracing headers.
- Integration role:
  - Completes the IPC stack for this subset: consumer/producer client code talks to service-side adapters built here, while the integration test uses `ServiceIPCHost`.
- Risks:
  - This build file is the only visible service-side artifact in the prompt; behavior details are elsewhere, so interface drift between client and service targets would surface at link/runtime rather than here.
- Study notes:
  - Use this target as the endpoint counterpart when mentally mapping client code paths from the consumer/producer IPC implementations.
