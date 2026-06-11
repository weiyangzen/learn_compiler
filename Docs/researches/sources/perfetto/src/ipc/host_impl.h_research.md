# Research: sources/perfetto/src/ipc/host_impl.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/host_impl.h`
Purpose: declares `HostImpl` and its nested per-client/per-service state. This is the structural definition for the implementation in `host_impl.cc`.

Important symbols: `kDefaultIpcTxTimeoutMs`, `ClientConnection` with buffered deserializer, received FD, Fuchsia send callback, UID/PID overrides, machine identity fields; `ExposedService` binds `ServiceID`, name, and owned `Service`. Integration role: exposes the event-listener hooks required by `base::UnixSocket::EventListener` and keeps socket/client/service maps. Risks/study notes: thread-affinity is enforced via `PERFETTO_THREAD_CHECKER`; `Initialize` is declared but not visible/used here, so current construction path is constructor-based.
