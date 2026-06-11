# Research: sources/perfetto/src/base/unix_socket.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/unix_socket.cc`
Large cross-platform socket abstraction covering AF_UNIX/INET/INET6/VSOCK address parsing, socket creation/configuration, blocking/nonblocking toggling, fd passing on POSIX, timeout handling, event-driven `UnixSocket` lifecycle, peer credential capture, and optional inotify-based socket-creation watch. Important symbols include `SockaddrAny`, `MakeSockAddr`, `UnixSocketRaw`, `UnixSocket`, `GetSockFamily`, `GetNetAddrInfo`, and `WatchUnixSocketCreation`; dependencies span file utils, task runner, time, flags, Android properties, and many OS socket APIs. Main risks/study points: behavior diverges significantly by OS (especially Windows async events, POSIX fd passing, VSOCK support, Apple timeout quirks), `UnixSocket::Send` forces a blocking send even though the socket is otherwise event-driven, stdout-like event callbacks can be invalidated by `Shutdown` via weak pointers, and address parsing is strict/hand-rolled (`host:port`, `[ipv6]:port`, `vsock://cid:port`, `@abstract`).
