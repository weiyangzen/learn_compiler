# Research: sources/perfetto/src/tracing/ipc/consumer/BUILD.gn

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/consumer/BUILD.gn`
- Purpose: GN target for the IPC consumer client implementation.
- Important configuration:
  - `source_set("consumer")` builds `consumer_ipc_client_impl.{cc,h}`.
  - Public deps include tracing core/IPC headers and generated IPC protos.
  - Links either monolithic `perfetto_ipc` or split `ipc:client` depending on `perfetto_component_type`.
- Dependencies:
  - Shared IPC `..:common`, `src/base`, public tracing includes, generated IPC protos.
- Integration role:
  - This is the transport implementation used by SDK-side consumers when talking to a remote tracing service over IPC.
- Risks:
  - Static vs component builds change the IPC dependency edge; packaging/link failures here can surface only in specific build modes.
- Study notes:
  - Pair this file with `consumer_ipc_client_impl.cc` to see how the target maps to functionality.
