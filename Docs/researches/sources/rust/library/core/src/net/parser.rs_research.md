# Research: sources/rust/library/core/src/net/parser.rs

## Purpose

`parser.rs` implements ASCII and `FromStr` parsing for IP and socket address types in `core::net`. It parses IPv4 addresses, IPv6 addresses with compression and embedded trailing IPv4 syntax, IPv4 socket addresses, bracketed IPv6 socket addresses with optional numeric scope IDs, and typed parse errors.

## Important APIs and Data Structures

- `Parser<'a>` holds the remaining input byte slice in `state`.
- `ReadNumberHelper` and `impl_helper!` provide generic checked arithmetic support for `u8`, `u16`, and `u32` parsing.
- Parser primitives include `read_atomically`, `parse_with`, `peek_char`, `read_char`, `read_given_char`, `read_separator`, and `read_number`.
- Address readers include `read_ipv4_addr`, `read_ipv6_addr`, `read_ip_addr`, `read_port`, `read_scope_id`, `read_socket_addr_v4`, `read_socket_addr_v6`, and `read_socket_addr`.
- Public parsing entry points are unstable `parse_ascii` methods on `IpAddr`, `Ipv4Addr`, `Ipv6Addr`, `SocketAddrV4`, `SocketAddrV6`, and `SocketAddr`, plus stable `FromStr` impls that delegate to `parse_ascii`.
- `AddrKind` distinguishes error contexts, and `AddrParseError(AddrKind)` provides user-facing `Display` messages and implements `Error`.

## Control Flow

Parsing is a small backtracking parser over bytes. `read_atomically` saves the current slice and restores it if the attempted parse returns `None`, letting callers try IPv4 before IPv6 or one syntax before another without consuming partial input. `parse_with` runs a parser and then requires full input consumption; leftover bytes cause a typed `AddrParseError`.

`read_number` consumes digits in the requested radix, enforces optional maximum digit count, optionally rejects leading zero prefixes, and uses checked arithmetic for unbounded-width `u32` parsing. IPv4 parsing reads exactly four decimal `u8` groups separated by dots, with leading zero prefixes rejected to avoid octal-looking forms.

IPv6 parsing uses an inner `read_groups` function to read colon-separated `u16` groups and optionally an embedded trailing IPv4 address, which occupies two groups. The outer parser reads the head groups, handles a required `::` only when fewer than eight groups were read, rejects embedded IPv4 before `::`, reads the tail into a seven-group buffer, and copies the tail to the end of the eight-group array so the gap represents compressed zero groups.

Socket parsing composes address parsing with port parsing. IPv4 sockets use `a.b.c.d:port`; IPv6 sockets require brackets, allow `%scope_id` after the IPv6 address, then require `]:port`. The general `SocketAddr` parser tries v4 first, then v6.

## Dependencies

The parser depends on `crate::net::{IpAddr, Ipv4Addr, Ipv6Addr, SocketAddr, SocketAddrV4, SocketAddrV6}`, `crate::str::FromStr`, `crate::fmt`, and `crate::error::Error`. It relies on constructors and `From` impls in `ip_addr.rs` and `socket_addr.rs`.

## Integration Points

This file is the only parsing implementation behind the public `FromStr` behavior for `core::net` address types. `net/mod.rs` re-exports `AddrParseError`, and the address/socket types expose parsing through their trait impls. The parser must stay consistent with formatting in `ip_addr.rs` and `socket_addr.rs`, although it accepts more IPv6 spellings than the canonical formatter emits.

## Risks

Backtracking correctness is critical: failed alternatives must restore state or a later valid parse may fail. IPv6 edge cases are easy to break, especially `::`, maximum group count, embedded IPv4 occupying two groups, and ensuring `::` compresses at least one zero group. Numeric parsing must reject overflowing ports and scope IDs, reject too-large IPv4 octets, and reject IPv4 leading-zero forms. The parser reads bytes as `char::from(u8)`, so it is ASCII-oriented; non-ASCII UTF-8 text becomes bytewise non-matching input. `AddrParseError` intentionally exposes only syntax categories, not detailed failure positions, so diagnostics are coarse.

## Test and Build Signals

Build signals include successful `core` compilation with stable `FromStr` impls and unstable `addr_parse_ascii` methods. Doctests cover basic IP and socket parsing and error-display contexts. High-value tests include IPv4 leading-zero rejection, port and scope overflow, full-consumption failures, IPv6 compression boundaries, embedded IPv4 before and after `::`, bracket requirements for IPv6 sockets, and correct `AddrParseError` messages for each target type.
