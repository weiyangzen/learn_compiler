# Research: sources/perfetto/src/tracing/ipc/producer/BUILD.gn

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/producer/BUILD.gn`
- Purpose: GN targets for producer-side IPC client code and relay client code.
- Important configuration:
  - `source_set("producer")` builds `producer_ipc_client_impl.{cc,h}` and depends on tracing core, base/version, shared IPC utilities, and either monolithic or split IPC client library.
  - `source_set("relay")` builds `relay_ipc_client.{cc,h}`.
- Dependencies:
  - Shared IPC `..:common`, generated IPC protos, `../../core`, base/version helpers.
- Integration role:
  - Produces the transport layer used by SDK producers and relay-service clients.
- Risks:
  - Same static-vs-component dependency split as consumer build; relay is separately packaged, so omissions can fail only in relay-specific consumers.
- Study notes:
  - This file separates normal producer IPC from relay-service IPC, which are related but not the same transport role.
