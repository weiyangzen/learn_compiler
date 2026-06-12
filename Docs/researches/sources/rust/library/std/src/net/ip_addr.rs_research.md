# Research: sources/rust/library/std/src/net/ip_addr.rs

## Purpose
This file re-exports IP address types from `core::net` into `std::net`. It keeps `std` address APIs aligned with the canonical core implementations.

## Important APIs and Data Structures
- `pub use core::net::IpAddr` is stable since the `ip_addr` feature.
- `pub use core::net::Ipv6MulticastScope` is unstable behind `feature = "ip"`.
- `pub use core::net::{Ipv4Addr, Ipv6Addr}` is stable since Rust 1.0.
- Test module inclusion is gated away from emscripten and WASI preview 1.

## Control Flow
There is no runtime control flow. The file only conditionally includes tests and re-exports types.

## Dependencies
The only substantive dependency is `core::net`, which owns the actual IP address type definitions and methods. It also depends on `net/mod.rs` to re-export the types from the `std::net` module.

## Integration Points
`std::net` exposes these re-exports alongside socket address and TCP/UDP types. Other files in this group, especially `socket_addr.rs` and `tcp.rs`, import `IpAddr`, `Ipv4Addr`, and `Ipv6Addr` from `crate::net`.

## Risks
- Stability attributes on re-exports must match the intended public API.
- Moving behavior between `core::net` and `std::net` could break documentation or downstream paths.
- Test gating must match targets where networking and address resolution tests are meaningful.

## Test/Build Signals
`sources/rust/library/std/src/net/ip_addr/tests.rs` checks `ToSocketAddrs` conversion for a socket address involving `Ipv4Addr`. Broader method behavior is validated in `core::net` tests, since implementations live there.
