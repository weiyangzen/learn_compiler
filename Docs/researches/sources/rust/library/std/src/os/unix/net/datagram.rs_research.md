# Research: sources/rust/library/std/src/os/unix/net/datagram.rs

## Purpose
Implements `UnixDatagram`, the Unix-domain datagram socket API.

## Important APIs/Data Structures
`UnixDatagram(Socket)` wraps the internal socket. Methods cover `bind`, `bind_addr`, `unbound`, `pair`, `connect`, `connect_addr`, `try_clone`, address queries, `recv`, `recv_from`, `send`, `send_to`, `send_to_addr`, ancillary send/receive, timeout getters/setters, nonblocking mode, `set_mark`, `take_error`, `shutdown`, `peek`, and `peek_from`. It implements raw fd and `OwnedFd` conversions.

## Control Flow
Binding creates an unbound datagram socket and calls `libc::bind`. Connecting calls `libc::connect` on the existing fd. `recv_from_flags` wraps `libc::recvfrom` inside `SocketAddr::new` so data count and sender address are returned together. Send-to paths call `libc::sendto` with `MSG_NOSIGNAL`; connected send/recv delegate to `Socket` read/write helpers.

## Dependencies
Depends on `Socket`, `SocketAddr`, `sockaddr_un`, `libc`, Unix fd traits, `Shutdown`, `Duration`, `cvt`, and ancillary helpers under cfg.

## Integration Points
Re-exported by `std::os::unix::net`. It shares `SocketAddr` and ancillary infrastructure with streams and listeners, and participates in `io_safety` via `AsFd`/`OwnedFd`.

## Risks
Datagram peer/address behavior varies by OS, especially unnamed sockets and Cygwin autobind behavior. Ancillary APIs are unstable and target-limited. Raw fd conversions transfer ownership and can leak or double-close if misused by unsafe callers.

## Test/Build Signals
Network tests cover bind/send/recv, connected datagrams, address-based connect/send, pairs, timeouts, abstract addresses, peeking, and ancillary fd/credential passing on supported targets.
