# Research: sources/rust/library/std/src/sys/net/connection/socket/hermit.rs

## Purpose
This file provides the Hermit-specific low-level `Socket` implementation used by the shared socket connection module.

## Important APIs/Data Structures
It exports `netc = hermit_abi`, `wrlen_t = usize`, `cvt_gai`, `init`, and `Socket(FileDesc)`. `Socket` implements creation, connect/connect_timeout, accept, duplicate, read/peek/read_buf, recv_from/peek_from, vectored I/O, timeouts, shutdown, linger, keepalive, nodelay, nonblocking, take_error, and raw fd access.

## Control Flow
`Socket::new` calls `hermit_abi::socket` and wraps the fd in `FileDesc`. Blocking connect delegates to `connect`; timeout connect toggles nonblocking, accepts `EINPROGRESS`, polls for writability until timeout, and checks `POLLHUP`/socket error. Reads use `recv` through `BorrowedCursor`, UDP receives use `recvfrom`, and writes/vectored I/O delegate to `FileDesc`. Socket options use shared `getsockopt`/`setsockopt`.

## Dependencies
It depends on `hermit_abi`, shared socket address conversion helpers, `FileDesc`, Hermit fd traits, `Duration`, `Instant`, `BorrowedBuf`, `BorrowedCursor`, and `IoSlice` types.

## Integration Points
Compiled as the `socket` submodule for Hermit by `socket/mod.rs`. The shared `TcpStream`, `TcpListener`, and `UdpSocket` wrappers call these `Socket` methods.

## Risks
`new_pair` is unimplemented. Timeout connect must restore blocking mode and handle interrupted polls correctly. Some constants in `take_error` refer to libc names, so ABI consistency matters. `cvt_gai` currently produces an empty detail string.

## Test/Build Signals
Hermit target builds and std networking tests validate this backend. No local tests are defined.
