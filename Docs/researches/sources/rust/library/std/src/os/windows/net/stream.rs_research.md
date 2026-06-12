# Research: sources/rust/library/std/src/os/windows/net/stream.rs

## Purpose
This file implements `UnixStream` for Windows AF_UNIX stream sockets.

## Important APIs/Data Structures
`UnixStream(Socket)` provides `connect`, `connect_addr`, address accessors, read/write timeout getters/setters, nonblocking mode, `shutdown`, `take_error`, `try_clone`, `Read`/`Write` impls, `AsSocket`, and raw socket conversions.

## Control Flow
`connect` converts a path to `SocketAddr`, starts Winsock, creates an AF_UNIX stream socket, and calls `connect`. Address methods call `getsockname` or `getpeername` via `SocketAddr::new`. I/O traits delegate to the inner sys socket, with owned `UnixStream` forwarding through borrowed `&UnixStream`.

## Dependencies
It depends on `SocketAddr`, `crate::sys::net::Socket`, Winsock startup, Windows socket options, `Shutdown`, `Duration`, and socket I/O-safety/raw traits.

## Integration Points
This is the client/connection half of unstable Windows Unix-domain socket support and is re-exported from `std::os::windows::net`.

## Risks
Runtime support requires a recent Windows version. Zero timeouts are rejected by the sys socket layer. `Write` for `&UnixStream` uses vectored writes; platform differences in socket write semantics matter.

## Test/Build Signals
Windows AF_UNIX tests should cover connect/listener interoperability, timeouts, nonblocking behavior, shutdown, cloning, raw socket conversions, and read/write trait behavior.
