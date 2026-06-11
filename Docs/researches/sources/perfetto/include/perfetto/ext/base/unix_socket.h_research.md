# Research: sources/perfetto/include/perfetto/ext/base/unix_socket.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/unix_socket.h`
Purpose: cross-platform socket abstraction ranging from raw send/recv wrappers to event-driven nonblocking connection management. Important symbols: `SockType`, `SockFamily`, `SockPeerCredMode`, `UnixSocketRaw`, `UnixSocket`, `EventListener`, `GetSockFamily`, `GetNetAddrInfo`, `SockShmemSupported`, and `WatchUnixSocketCreation`. Dependencies/integration: central to IPC, HTTP server, and task-runner FD watch integration; peer UID/PID support is platform-specific. Risks/study: state machine semantics are strict, send/receive may transfer FDs on POSIX, and address-family parsing plus Windows/Unix divergence make this one of the more important transport headers.
