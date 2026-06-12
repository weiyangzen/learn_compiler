# Research: sources/rust/library/std/src/sys/net/connection/uefi/tcp.rs

## Purpose
Defines the transport selector for UEFI TCP support. Currently it only supports IPv4 via the TCP4 firmware protocol and rejects IPv6.

## Important APIs/Data Structures
`Tcp` is an enum with one variant, `V4(tcp4::Tcp4)`. It has methods for `connect`, `bind`, `accept`, scalar and vectored read/write, `ttl`, `nodelay`, `peer_addr`, and `socket_addr`. It is marked `Send` with a UEFI-specific safety rationale.

## Control Flow
Connection and binding match on `SocketAddr`: IPv4 creates a `Tcp4`, configures it as active or passive, then connects or returns a listener-ready handle; IPv6 calls `unsupported`. Other methods dispatch directly to the contained `Tcp4`.

## Dependencies
Depends on `tcp4::Tcp4`, `SocketAddr`, `NonNull`, UEFI helper conversions, IO slice types, and `crate::sys::pal::unsupported`.

## Integration Points
Used by `uefi/mod.rs` as the inner engine for `TcpStream` and `TcpListener`. It converts firmware `ConfigData` back into Rust `SocketAddr` values for public address queries.

## Risks
`nodelay` reads `enable_nagle` from a firmware control option pointer, but returns unsupported if the pointer is null. The apparent meaning may be inverted because `enable_nagle` being true means Nagle is enabled while `nodelay` normally means disabled. IPv6 is structurally unsupported until a TCP6 variant is added.

## Test/Build Signals
Build validates enum dispatch and helper API signatures. Runtime signals should cover IPv4 connect/bind/accept, `peer_addr`, `socket_addr`, TTL extraction, and `nodelay` behavior against a firmware implementation.
