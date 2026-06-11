# Research: sources/perfetto/include/perfetto/ext/ipc/client.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/client.h`
Purpose: abstract client-side IPC multiplexer for generated service proxies. Important symbols: `Client`, nested `ConnArgs`, `CreateInstance`, `BindService`, `UnbindService`, and `TakeReceivedFD`. Dependencies/integration: depends on `UnixSocket`, `TaskRunner`, `WeakPtr<ServiceProxy>`, and supports either named-socket connect/retry or adopting an already-connected socket. Risks/study: received FD handling is single-slot and move-based, so callers must drain it promptly.
