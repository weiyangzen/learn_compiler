# Research: sources/rust/library/std/src/sys/net/connection/xous/tcplistener.rs

## Purpose
Implements `TcpListener` for Xous through manual IPC with the Xous net server.

## Important APIs/Data Structures
`TcpListener` stores an atomic fd, local `SocketAddr`, clone reference count, and nonblocking flag in `Arc<Atomic<_>>` fields. `bind`, `socket_addr`, `accept`, `duplicate`, TTL methods, `take_error`, and `set_nonblocking` provide the standard listener surface.

## Control Flow
`bind` uses `each_addr`, serializes port and IP into a `ConnectRequest`, and sends `StdTcpListen`. `accept` lends a `ReceiveData` buffer using `StdTcpAccept`, decodes errors or peer address data, then rebinds a replacement listener fd before returning the accepted `TcpStream`. `Drop` closes the fd only when the clone count reaches zero.

## Dependencies
Depends on Xous `lend_mut`/`blocking_scalar`, service enums, shared `NetError`, buffer structs, `TcpStream::from_listener`, atomic types, and address types.

## Integration Points
Re-exported by `xous/mod.rs` and used by `std::net::TcpListener`. It also creates streams that integrate with `tcpstream.rs` through an accepted fd and address metadata.

## Risks
The listener fd is replaced after each accept, so failures during replenishment can leave accepted connections completed but no listener returned. The manual byte offsets for IPv4/IPv6 and ports must match the net server. Drop unwraps the close IPC result. `set_only_v6` and `only_v6` remain unsupported.

## Test/Build Signals
Runtime signals should cover bind with port zero, accept in blocking and nonblocking modes, TTL set/get, clone/drop behavior, error mapping for socket-in-use and would-block, and listener replenishment.
