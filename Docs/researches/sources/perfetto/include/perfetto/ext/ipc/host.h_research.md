# Research: sources/perfetto/include/perfetto/ext/ipc/host.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/host.h`
Purpose: abstract host-side IPC registry and dispatcher. Important symbols: `Host::CreateInstance` overloads, `CreateInstance_Fuchsia`, `ExposeService`, `AdoptConnectedSocket_Fuchsia`, and `SetSocketSendTimeoutMs`. Dependencies/integration: builds atop `UnixSocket`, `TaskRunner`, and `Service` implementations. Risks/study: socket mode differs across platforms, and Fuchsia’s adopt/send-fd callback path is a distinct integration mode.
