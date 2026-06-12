# Research: sources/rust/src/tools/miri/src/shims/unix/socket.rs

## Purpose

This file implements Miri's host-backed Unix TCP socket shim. It models `AF_INET`/`AF_INET6` stream sockets with bind/listen/accept/connect/send/recv/options/name/shutdown support, using nonblocking `mio` sockets and Miri's blocking I/O scheduler.

## Important APIs and Data Structures

- `SocketFamily` tracks IPv4 versus IPv6 and enforces address-family consistency.
- `SocketState` models the lifecycle: `Initial`, `Bound(SocketAddr)`, `Listening(TcpListener)`, `Connecting(TcpStream)`, `Connected(TcpStream)`, and `ConnectionFailed(TcpStream)`.
- `Socket` stores family, state, nonblocking mode, readiness, and pending async `SO_ERROR`.
- `FileDescription for Socket` implements read/write/fcntl-style flag behavior and destruction/deregistration.
- `UnixFileDescription for Socket` implements `ioctl(FIONBIO)` and epoll readiness exposure.
- Public `EvalContextExt` methods implement `socket`, `bind`, `listen`, `accept4`, `connect`, `send`, `recv`, `setsockopt`, `getsockopt`, `getsockname`, `getpeername`, and `shutdown`.
- Private helpers implement blocking/nonblocking accept/send/recv, connection completion, failure checks, and `SO_ERROR` updates.

## Control Flow

`socket` validates isolation, domain, type flags, and protocol, then creates an fd containing an initial `Socket`. `bind` reads a target sockaddr, checks fd/type/family/state, and records the bound address without creating a host socket. `listen` turns a bound address into a host `TcpListener`, moves to `Listening`, and registers with blocking I/O. `accept4` validates flags and state, then either attempts a nonblocking accept or blocks for read readiness; accepted streams become new connected socket fds.

`connect` starts a nonblocking `TcpStream::connect`, registers it with blocking I/O, and either returns `EINPROGRESS` for nonblocking sockets or waits until writable/error readiness establishes or fails the connection. `send` and `recv` validate flags such as `MSG_DONTWAIT`, `MSG_NOSIGNAL`, `MSG_PEEK`, and `MSG_CMSG_CLOEXEC`, call `ensure_connected`, and then either perform one nonblocking host operation or block until readiness. Short reads/writes adjust readiness or force an edge depending on host polling semantics. Options are limited to `SO_REUSEADDR`, `SO_NOSIGPIPE`, `SO_ERROR`, `IP_TTL`, and `TCP_NODELAY`. Name queries write target sockaddr structures through `socket_address.rs`, and `shutdown` updates host shutdown state plus readiness bits.

## Dependencies

The implementation depends on `mio::net::{TcpListener, TcpStream}`, Miri fd tables, `FileDescription` and `UnixFileDescription`, blocking I/O registration, epoll readiness helpers, socket address conversion helpers, target libc constants, target OS detection, host I/O read/write bridges, isolation checks, and last-error mapping.

## Integration Points

Unix foreign item routers call these methods for libc socket APIs, and Linux-like syscall dispatch uses `accept4`. The fd table treats `Socket` as a file description, so generic `read`, `write`, `fcntl`, close, and epoll code can interact with it. `socket_address.rs` handles target memory layout for addresses. Blocking operations integrate with Miri's scheduler through `block_thread_for_io`.

## Risks

The shim supports only TCP stream sockets for IPv4/IPv6. UDP, Unix-domain sockets, raw sockets, many flags, and many socket options are unsupported. Behavior depends on host socket semantics even when emulating a different Unix target, and the file contains compatibility adjustments for Windows-host connection/name/readiness differences. A failed connect moves the socket into an unsupported unspecified state. Readiness and edge behavior is approximate, especially for short I/O on hosts without epoll/kqueue semantics.

## Test and Build Signals

Build signals are successful compilation with `mio` and Unix fd/epoll traits. Runtime signals include TCP bind/listen/accept/connect smoke tests, nonblocking `EINPROGRESS` and `EWOULDBLOCK` behavior, send/recv/read/write equivalence, `SO_ERROR` clearing, TTL and nodelay option tests, `getsockname`/`getpeername` address writes, shutdown readiness for epoll, and isolation-mode rejection of socket creation.
