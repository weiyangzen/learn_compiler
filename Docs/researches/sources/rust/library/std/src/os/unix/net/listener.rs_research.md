# Research: sources/rust/library/std/src/os/unix/net/listener.rs

## Purpose
Implements `UnixListener`, the Unix-domain stream server socket API and incoming connection iterator.

## Important APIs/Data Structures
`UnixListener(Socket)` wraps the internal socket. Public APIs include `bind`, `bind_addr`, `accept`, `try_clone`, `local_addr`, `set_nonblocking`, `take_error`, and `incoming`. `Incoming<'a>` is an iterator over accepted `UnixStream` results.

## Control Flow
Binding creates an `AF_UNIX`/`SOCK_STREAM` socket, builds or consumes a `SocketAddr`, calls `libc::bind`, then `libc::listen` with target-specific backlog constants. `accept` delegates to `Socket::accept`, wraps the returned socket as `UnixStream`, and parses the peer address. The iterator repeatedly calls `accept` and never returns `None`.

## Dependencies
Depends on `Socket`, `UnixStream`, `SocketAddr`, `sockaddr_un`, `libc`, `cvt`, and Unix fd ownership traits.

## Integration Points
Re-exported by `std::os::unix::net`. It is the server endpoint used by `UnixStream::connect` tests and examples. Raw fd and `OwnedFd` conversions integrate with the Unix fd safety API.

## Risks
Backlog behavior is target-specific and sometimes uses `-1` to request OS maximum/capping behavior. Socket path validation comes from `sockaddr_un`. `Incoming::size_hint` returns `usize::MAX`, reflecting an unbounded blocking stream rather than a finite iterator.

## Test/Build Signals
Network tests cover binding, accepting, cloning, incoming iteration, long path rejection, abstract namespace binding on supported targets, and timeout-related listener setup.
