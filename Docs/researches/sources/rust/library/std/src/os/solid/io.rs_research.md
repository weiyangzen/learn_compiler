# Research: sources/rust/library/std/src/os/solid/io.rs

## Purpose
Defines SOLID socket descriptor ownership and raw descriptor extension traits, analogous to Unix fd safety APIs but backed by SOLID socket ABI calls.

## Important APIs/Data Structures
`RawFd` is `i32`. `BorrowedFd<'socket>` and `OwnedFd` are transparent wrappers around `ValidRawFd`, excluding the invalid `-1` descriptor. Traits include `AsFd`, `AsRawFd`, `FromRawFd`, and `IntoRawFd`. The module also implements `io::IsTerminal` and descriptor conversions for `TcpStream`, `TcpListener`, and `UdpSocket`.

## Control Flow
`BorrowedFd::borrow_raw` and `OwnedFd::from_raw_fd` validate the descriptor niche. Cloning calls SOLID socket `dup`; dropping `OwnedFd` calls SOLID socket `close`. Macro-generated impls convert between standard network types and `OwnedFd` by moving through internal socket wrappers.

## Dependencies
Depends on `crate::sys::abi::sockets::{dup, close}`, `crate::sys::net::Socket`, standard network types, and internal `AsInner`/`FromInner`/`IntoInner` conversion traits.

## Integration Points
Exported through `std::os::solid::io` and the SOLID prelude. It is the SOLID-specific equivalent of `std::os::fd`/Unix fd ownership for socket resources.

## Risks
The safety boundary is raw descriptor ownership: `FromRawFd` and `borrow_raw` require callers to supply valid open descriptors. Dropping forged or duplicated incorrectly owned `OwnedFd` can close resources unexpectedly. The invalid descriptor invariant assumes `SOLID_NET_INVALID_FD` is `-1`.

## Test/Build Signals
No local tests are present. Signals include SOLID target compilation, network type conversion coverage, and descriptor leak/double-close tests in lower-level socket code.
