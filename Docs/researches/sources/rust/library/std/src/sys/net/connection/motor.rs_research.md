# Research: sources/rust/library/std/src/sys/net/connection/motor.rs

## Purpose
This file implements `std::net` connection types for Motor OS using `moto_rt` networking and file-descriptor APIs.

## Important APIs/Data Structures
Types are `Socket(FileDesc)`, `TcpStream`, `TcpListener`, `UdpSocket`, and `LookupHost`. Helpers are `into_netc` and `from_netc`. It implements fd traits and `AsInner`/`FromInner` conversions.

## Control Flow
TCP connect/bind/accept, UDP bind/connect/send/receive, timeout, nonblocking, TTL, multicast, and socket-option operations delegate to `moto_rt::net` or `moto_rt::fs`, mapping errors through `map_motor_error`. Address arguments are resolved with `ToSocketAddrs` and the first address is used. Vectored I/O transmutes Motor `IoSlice` wrappers to slice arrays before calling Motor vectored APIs. Lookup returns a `VecDeque` of runtime socket addresses.

## Dependencies
It depends on `moto_rt`, `FileDesc`, fd traits, Rust `SocketAddr` types, `Duration`, `IoSlice`, `IoSliceMut`, and `map_motor_error`.

## Integration Points
Selected for `target_os = "motor"` by `connection/mod.rs`. It provides the backend for `TcpStream`, `TcpListener`, `UdpSocket`, DNS lookup, and fd ownership conversions on Motor.

## Risks
Using only the first resolved address differs from the shared `each_addr` retry behavior. Unsafe transmutes for vectored I/O depend on Motor `IoSlice` representation matching `&[u8]`/`&mut [u8]` slices. `from_netc` panics on unexpected address families. Keepalive is unsupported.

## Test/Build Signals
Motor target builds and networking integration tests are the primary signals. There are no file-local tests.
