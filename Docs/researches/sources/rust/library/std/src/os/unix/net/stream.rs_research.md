# Research: sources/rust/library/std/src/os/unix/net/stream.rs

## Purpose
Implements `UnixStream`, the connected Unix-domain byte-stream socket API.

## Important APIs/Data Structures
`UnixStream(Socket)` wraps the internal socket. APIs include `connect`, `connect_addr`, `pair`, `try_clone`, `local_addr`, `peer_addr`, `peer_cred`, timeout setters/getters, `set_nonblocking`, `set_mark`, `take_error`, `shutdown`, `peek`, ancillary send/receive, and `Read`/`Write` impls. It implements raw fd and `OwnedFd` conversions.

## Control Flow
Connecting creates an `AF_UNIX`/`SOCK_STREAM` socket, builds a raw address, and calls `libc::connect`. `pair` delegates to `Socket::new_pair`. Address queries use `getsockname`/`getpeername` through `SocketAddr::new`. Read/write impls for owned streams delegate through borrowed `&UnixStream`; borrowed writes send with `MSG_NOSIGNAL`.

## Dependencies
Depends on `Socket`, `SocketAddr`, `sockaddr_un`, `libc`, Unix fd traits, `Shutdown`, `Duration`, `IoSlice`/`IoSliceMut`, optional `ucred`, and ancillary helpers under cfg.

## Integration Points
Re-exported by `std::os::unix::net`, accepted by `UnixListener`, and used by ancillary and peer credential APIs. Implements `AsInner<Socket>` so platform-specific extension traits can delegate to socket internals.

## Risks
Raw fd conversions and `FromRawFd` are unsafe ownership boundaries. `MSG_NOSIGNAL` availability is cfg-managed. Peer credential availability and semantics differ by target. Ancillary methods expose raw received fds that callers must manage.

## Test/Build Signals
Network tests cover basic client/server flow, pairs, cloning, vectored I/O, timeouts, abstract addresses, peeking, and ancillary fd passing. `ucred` tests cover peer credentials on supported targets.
