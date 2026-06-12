# Research: sources/rust/library/std/src/sys/net/connection/wasip1.rs

## Purpose
Implements the limited WASIp1 networking surface for `std::net`, mostly by wrapping inherited file descriptors rather than creating or resolving sockets.

## Important APIs/Data Structures
`Socket(FileDesc)` supplies fd ownership and raw fd traits. `TcpStream { inner: Socket }`, `TcpListener { inner: Socket }`, and `UdpSocket { inner: Socket }` expose the common net interface. `LookupHost(!)` remains unsupported.

## Control Flow
TCP connect, bind, address queries, timeouts, duplication, and most options return unsupported. Stream reads and writes delegate to `FileDesc` scalar or vectored IO. `shutdown` calls `wasip1::sock_shutdown`. Listener `accept` calls `wasip1::sock_accept`, wraps the returned fd in a `TcpStream`, and returns an unspecified IPv4 address because WASIp1 lacks socket address reporting. Nonblocking mode edits fd flags through `fd_fdstat_get` and `fd_fdstat_set_flags`.

## Dependencies
Depends on WASI fd traits, `FileDesc`, raw WASIp1 functions/constants, `err2io`, shared IO slice types, and `unsupported`.

## Integration Points
This backend lets WASIp1 programs use preopened or externally supplied sockets through `FromRawFd`/`FromInner`, even though socket creation and addressing are not available.

## Risks
The accepted peer address is synthetic, which can surprise users expecting real remote addresses. Nonblocking changes mutate fd flags globally for the descriptor. UDP type exists for API parity but all operational methods are unsupported.

## Test/Build Signals
Build with `#![forbid(unsafe_op_in_unsafe_fn)]` catches unsafe hygiene. Runtime signals include fd-based TCP read/write, accept on an inherited listener, shutdown, and nonblocking flag toggling under WASIp1.
