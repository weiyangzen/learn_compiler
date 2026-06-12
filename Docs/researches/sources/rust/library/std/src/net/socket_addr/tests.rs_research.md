# Research: sources/rust/library/std/src/net/socket_addr/tests.rs

## Purpose
This file tests socket address conversion, parsing, formatting, mutation, version checks, ordering, and a malformed-address regression relevant to UDP binding.

## Important APIs and Data Structures
- Imports all public `crate::net::*` items plus test helpers `sa4`, `sa6`, and `tsa`.
- Tests `ToSocketAddrs` for IP/port tuples, string/port tuples, `str`, borrowed `String`, owned `String`, and existing socket addresses.
- Exercises `SocketAddrV4`, `SocketAddrV6`, and enum `SocketAddr` methods such as `set_ip`, `set_port`, `set_flowinfo`, `set_scope_id`, `is_ipv4`, and `is_ipv6`.

## Control Flow
Conversion tests construct expected addresses and compare them with vectors returned by `tsa`. Formatting tests create shortest, longest, padded, precision-limited, IPv4-mapped, IPv4-compatible, scoped IPv6, and ordinary IPv4/IPv6 string outputs. Mutation tests modify address components and assert the new state. Comparison tests verify equality and ordering across address and port differences. `bind_udp_socket_bad` attempts to bind a malformed IPv6-like string and expects failure.

## Dependencies
The file depends on `std::net` public APIs, `UdpSocket::bind`, and `net::test` helper functions. Some localhost assertions are disabled for SGX because host lookup behavior differs there.

## Integration Points
These tests protect the `ToSocketAddrs` contract used by TCP and UDP APIs. Formatting and mutation assertions cover methods implemented in `core::net` but exposed through `std::net` re-exports. The malformed bind test connects parsing behavior to actual UDP binding safety.

## Risks
- DNS-dependent localhost tests can vary by environment, so they are conditionally guarded.
- Formatting rules for IPv6 compression, scope IDs, padding, and precision are user-visible and easy to regress.
- The malformed input regression exists because earlier parsing could accidentally pass junk into DNS and then bind unexpectedly.

## Test/Build Signals
Passing signals include exact `Ok(vec![addr])` conversions for literal addresses, localhost resolution containing `127.0.0.1` where supported, expected formatting strings, successful component mutation, expected ordering comparisons, and error return from `UdpSocket::bind` on invalid input.
