# Research: sources/perfetto/src/ipc/client_impl.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/client_impl.h`
- Purpose: declaration of the concrete IPC client and its internal request bookkeeping.
- Important symbols/config: `QueuedRequest` stores request type, id, service proxy, and method name; member state includes reconnect controls, socket, deserializer, pending fd, binding maps, and `WeakPtrFactory<Client>`.
- Dependencies/integration: implements both `ipc::Client` and `base::UnixSocket::EventListener`.
- Risks/study notes: `socket_name_` is a raw `const char*`, so lifetime is assumed to outlive the client. `WeakPtrFactory<Client>` is intentionally last to enforce destruction ordering.
