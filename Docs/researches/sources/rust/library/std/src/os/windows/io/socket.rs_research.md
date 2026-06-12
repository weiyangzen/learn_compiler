# Research: sources/rust/library/std/src/os/windows/io/socket.rs

## Purpose
This file implements I/O-safety wrappers and traits for Windows `SOCKET` values.

## Important APIs/Data Structures
`BorrowedSocket<'a>` and `OwnedSocket` wrap `RawSocket` with a `NotAllOnes` niche so `INVALID_SOCKET` is unrepresentable. `AsSocket` borrows sockets from wrappers and standard network types. Conversions move between `TcpStream`, `TcpListener`, `UdpSocket`, and `OwnedSocket`.

## Control Flow
`borrow_raw` and `from_raw_socket` reject `INVALID_SOCKET` through `ValidRawSocket::new(...).expect`. `OwnedSocket::drop` calls `closesocket`. `try_clone_to_owned` duplicates sockets with `WSADuplicateSocketW` and `WSASocketW`, retrying without `WSA_FLAG_NO_HANDLE_INHERIT` for older behaviors and then clearing inheritance manually.

## Dependencies
It depends on raw socket traits, `core::num::niche_types::NotAllOnes`, Winsock APIs, `crate::sys::net::cvt`, and standard network types.

## Integration Points
The module powers Windows socket I/O safety and is re-exported from `std::os::windows::io`. Windows AF_UNIX and TCP/UDP APIs use these traits for raw interop.

## Risks
Socket duplication has compatibility branches and inheritance semantics; mistakes can leak inheritable sockets into child processes. The raw socket type is `u64` on 64-bit, with noted provenance casting when treated as a handle for `SetHandleInformation`.

## Test/Build Signals
`io/tests.rs` verifies niche optimization and min/max raw socket round trips. Runtime socket tests should cover cloning, drop cleanup, and UWP unsupported inheritance behavior.
