# Research: sources/rust/library/coretests/benches/net/addr_parser.rs

## Purpose

Benchmarks parsing of IPv4, IPv6, generic IP, and socket address string forms.

## Important APIs and Data Structures

Important constants are `IPV4_STR`, `IPV4_STR_PORT`, `IPV6_STR_FULL`, `IPV6_STR_COMPRESS`, `IPV6_STR_V4`, `IPV6_STR_PORT`, and `IPV6_STR_PORT_SCOPE_ID`. Benchmarks use `Ipv4Addr`, `Ipv6Addr`, `IpAddr`, `SocketAddrV4`, `SocketAddrV6`, `SocketAddr`, and `FromStr`.

## Control Flow

Each benchmark black-boxes one constant string and calls `.parse::<Type>()` inside `Bencher::iter`. The set covers full and compressed IPv6, IPv6 with embedded IPv4, socket ports, and scoped IPv6 socket addresses.

## Dependencies

Depends on `core::net`, `core::str::FromStr`, and `test::{Bencher, black_box}`.

## Integration Points

Included through `net/mod.rs` and then `benches/lib.rs`. It provides parser performance signals for core networking address types.

## Risks

Only successful parse paths are covered, so invalid-input error paths are not measured. The constants are fixed and may not represent all parser branch behavior.

## Test and Build Signals

Build signal is availability of core net address parsers. Runtime signal is benchmark output for each address form and target type.
