# Research: sources/rust/library/core/src/net/socket_addr.rs

## Purpose

`socket_addr.rs` implements portable socket address value types for `core::net`: `SocketAddr`, `SocketAddrV4`, and `SocketAddrV6`. It combines IP addresses with ports and, for IPv6, flow information and scope IDs. It also provides constructors, accessors, setters, conversions, formatting, and variant checks.

## Important APIs and Data Structures

- `SocketAddr` is an enum with `V4(SocketAddrV4)` and `V6(SocketAddrV6)` variants.
- `SocketAddrV4` stores `ip: Ipv4Addr` and `port: u16`.
- `SocketAddrV6` stores `ip: Ipv6Addr`, `port: u16`, `flowinfo: u32`, and `scope_id: u32`.
- `SocketAddr::new`, `ip`, `set_ip`, `port`, `set_port`, `is_ipv4`, and `is_ipv6` provide variant-independent operations.
- `SocketAddrV4::new`, `ip`, `set_ip`, `port`, and `set_port` provide IPv4-specific operations.
- `SocketAddrV6::new`, `ip`, `set_ip`, `port`, `set_port`, `flowinfo`, `set_flowinfo`, `scope_id`, and `set_scope_id` provide IPv6-specific operations.
- Conversion impls support `From<SocketAddrV4>`, `From<SocketAddrV6>`, and `From<(I, u16)> where I: Into<IpAddr>`.
- `Display` and `Debug` impls render IPv4 as `ip:port` and IPv6 as `[ip]:port` or `[ip%scope_id]:port`.

## Control Flow

`SocketAddr::new` matches on `IpAddr` and constructs the corresponding concrete socket type. Accessors and setters match on the enum variant and delegate to the concrete type. `SocketAddr::set_ip` preserves the current port; if the new IP has the same family, it mutates the existing inner address, and if the family changes, it replaces the enum with a freshly constructed socket address whose IPv6 `flowinfo` and `scope_id` default to zero.

Concrete IPv4 setters directly mutate the stored IP or port. Concrete IPv6 setters directly mutate IP, port, flowinfo, or scope ID. Formatting branches on whether the formatter has width or precision requirements. The fast path writes directly to the formatter; the padded path writes into a fixed-size `DisplayBuffer` sized for the longest address representation and then calls `Formatter::pad`.

## Dependencies

This file depends on `super::display_buffer::DisplayBuffer`, `crate::fmt::{self, Write}`, and `crate::net::{IpAddr, Ipv4Addr, Ipv6Addr}`. Parsing for these types is implemented separately in `parser.rs`, which constructs these structs through their public constructors.

## Integration Points

`socket_addr.rs` is re-exported by `net/mod.rs` as the public socket-address API. It integrates with `ip_addr.rs` for IP storage, comparison, and display, and with `parser.rs` for `FromStr` implementations. These types are portable logical socket addresses, not OS socket ABI layouts, so platform-specific networking layers should convert to OS representations outside this file.

## Risks

The layout is intentionally Rust-defined and not an ABI contract; code must not assume it matches `sockaddr_in` or `sockaddr_in6`. `SocketAddr::set_ip` can silently drop IPv6 flowinfo and scope ID when switching between address families and back because it reconstructs from only the new IP and existing port. Formatting must keep IPv6 bracketed to disambiguate port separators and must include `%scope_id` only when nonzero. `DisplayBuffer` sizes must stay large enough for worst-case formatted addresses, including `u32::MAX` scope IDs and `65535` ports.

## Test and Build Signals

Build signals include successful compilation of const constructors and setters under their stability attributes. Doctests cover basic construction, parsing expectations, accessors, setters, variant checks, flowinfo, scope IDs, and formatting examples. Useful tests include cross-family `set_ip`, maximum port and scope ID formatting, padded formatting with width/precision, tuple conversion from IPv4 and IPv6 inputs, and equality/order/hash behavior for all fields.
