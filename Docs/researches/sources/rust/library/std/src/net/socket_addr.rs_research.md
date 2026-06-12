# Research: sources/rust/library/std/src/net/socket_addr.rs

## Purpose
This file re-exports socket address types from `core::net` and defines the `ToSocketAddrs` trait plus its standard implementations. The trait is the address-resolution abstraction used by TCP and UDP constructors.

## Important APIs and Data Structures
- Re-exports `SocketAddr`, `SocketAddrV4`, and `SocketAddrV6`.
- Defines stable trait `ToSocketAddrs` with associated iterator type `Iter` and method `to_socket_addrs(&self)`.
- Implements `ToSocketAddrs` for `SocketAddr`, `SocketAddrV4`, `SocketAddrV6`, `(IpAddr, u16)`, `(Ipv4Addr, u16)`, `(Ipv6Addr, u16)`, `(&str, u16)`, `(String, u16)`, `str`, `&[SocketAddr]`, `&T where T: ToSocketAddrs`, and `String`.

## Control Flow
Direct address types return one-element iterators. Tuple IP forms construct the appropriate `SocketAddr` variant. `(&str, u16)` first attempts to parse the host as an `IpAddr`; on failure it calls `crate::sys::net::lookup_host`. `str` first attempts to parse as a full `SocketAddr`; on failure it calls `crate::sys::net::lookup_host_string`. Slice implementations clone existing addresses, and reference/String implementations delegate to the underlying string or referenced value.

## Dependencies
The file depends on `core::net` for socket address types, `crate::net` IP re-exports, `crate::sys::net` DNS/host lookup functions, and standard iterator/container modules from `crate::{io, iter, option, slice, vec}`.

## Integration Points
`TcpStream::connect`, `TcpListener::bind`, and UDP APIs accept generic `A: ToSocketAddrs`. This file is therefore the bridge between ergonomic address inputs and platform-specific name resolution. It also defines the behavior relied on by `std::net` documentation examples.

## Risks
- Hostname resolution may block and has platform-specific behavior.
- Parsing must prefer literal IP/socket forms before DNS to avoid unnecessary lookups and incorrect handling of malformed addresses.
- The string parsing fallback can send invalid inputs to DNS unless parse failure is handled carefully; tests include regression coverage for malformed IPv6-like strings.
- Iterator types are part of trait implementations and affect type inference and allocation behavior.

## Test/Build Signals
`sources/rust/library/std/src/net/socket_addr/tests.rs` validates tuple/string/String conversions, localhost lookup where supported, formatting, mutation methods, version predicates, comparison behavior, and a UDP bind regression for malformed input.
