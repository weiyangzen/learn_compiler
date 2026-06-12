# Research: sources/rust/library/core/src/net/mod.rs

## Purpose

`net/mod.rs` is the public module shell for `core::net`. It documents the networking primitive types, marks the module stable under `ip_in_core`, re-exports the public address and parser error types, and declares the internal implementation modules.

## Important APIs and Data Structures

- Public re-exports from `ip_addr`: `IpAddr`, `Ipv4Addr`, `Ipv6Addr`, and `Ipv6MulticastScope`.
- Public re-export from `parser`: `AddrParseError`.
- Public re-exports from `socket_addr`: `SocketAddr`, `SocketAddrV4`, and `SocketAddrV6`.
- Private submodules: `display_buffer`, `ip_addr`, `parser`, and `socket_addr`.

## Control Flow

There is no runtime control flow in this file. Compilation loads the four private submodules and exposes selected items through `pub use` statements. The module-level docs describe the relationship between umbrella enums and concrete IPv4/IPv6 address types.

## Dependencies

This module depends only on sibling modules in `core::net`. `display_buffer` remains private but is used by `ip_addr.rs` and `socket_addr.rs` formatting paths. `parser`, `ip_addr`, and `socket_addr` are private implementation modules whose selected types are surfaced through this file.

## Integration Points

`mod.rs` is the integration boundary for `core::net` consumers. Any item re-exported here becomes part of the module API path, such as `core::net::IpAddr` and `core::net::SocketAddr`. It also carries stability metadata, so the compiler and documentation tooling use this file to expose stable networking primitives from `core`.

## Risks

The main risk is accidental API-surface change. Removing, renaming, or changing stability attributes on re-exports would affect downstream imports even if implementation files still compile. Making internal modules public or exposing additional items would also change the module boundary. Documentation drift is possible because this file summarizes organization while implementation details live elsewhere.

## Test and Build Signals

Build signals are successful compilation of `core::net` and rustdoc generation with the expected public items. API tests should confirm that the re-exported names resolve from `core::net`, while implementation modules remain private. Doctests and downstream tests for `IpAddr`, `Ipv4Addr`, `Ipv6Addr`, `AddrParseError`, `SocketAddr`, `SocketAddrV4`, and `SocketAddrV6` indirectly validate this module wiring.
