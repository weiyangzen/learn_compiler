# Research: sources/rust/library/std/src/os/windows/net/listener.rs

## Purpose
This file implements `UnixListener` for Windows AF_UNIX stream sockets.

## Important APIs/Data Structures
`UnixListener(Socket)` wraps the sys socket. It provides `bind`, `bind_addr`, `accept`, `local_addr`, `try_clone`, `set_nonblocking`, `take_error`, `incoming`, raw socket conversions, and `IntoIterator` for `&UnixListener`. `Incoming<'a>` yields accepted streams.

## Control Flow
`bind` converts a path to `SocketAddr`, starts Winsock, creates an AF_UNIX stream socket, calls `bind`, then `listen`. `accept` asks the inner socket for a connection and fills `SOCKADDR_UN`, then validates it through `SocketAddr::from_parts`. `Incoming::next` never returns `None`.

## Dependencies
It depends on `SocketAddr`, `UnixStream`, `crate::sys::net::Socket`, Winsock startup, Windows socket constants/functions, and raw socket traits.

## Integration Points
The module is re-exported by unstable `std::os::windows::net` and pairs with `stream.rs` to provide Unix-domain socket server support on Windows 10 17063 and later.

## Risks
Runtime support depends on OS version. Path cleanup is not handled here. The incoming iterator is infinite by contract and yields repeated errors rather than terminating.

## Test/Build Signals
Windows AF_UNIX tests should cover bind/listen/accept, nonblocking `WouldBlock`, address reporting, cloning behavior, and raw socket ownership conversions.
