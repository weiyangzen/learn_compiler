# Research: sources/rust/library/core/src/net/ip_addr.rs

## Purpose

`ip_addr.rs` implements the `core::net` IP address value types: `IpAddr`, `Ipv4Addr`, `Ipv6Addr`, and the unstable `Ipv6MulticastScope`. It provides construction, byte/bit conversion, address classification predicates, canonicalization of IPv4-mapped IPv6 addresses, formatting, ordering, hashing, and stable bitwise operations for IPv4 and IPv6 addresses.

## Important APIs and Data Structures

- `IpAddr` is an enum with `V4(Ipv4Addr)` and `V6(Ipv6Addr)` variants. It forwards common predicates such as `is_unspecified`, `is_loopback`, `is_global`, `is_multicast`, `is_documentation`, and `is_benchmarking` to the variant type.
- `Ipv4Addr` stores four octets in `[u8; 4]`. Key APIs include `new`, `BITS`, `to_bits`, `from_bits`, `LOCALHOST`, `UNSPECIFIED`, `BROADCAST`, `octets`, `from_octets`, `as_octets`, classification predicates, and `to_ipv6_compatible` / `to_ipv6_mapped`.
- `Ipv6Addr` stores sixteen octets in `[u8; 16]`. Key APIs include `new`, `BITS`, `to_bits`, `from_bits`, `LOCALHOST`, `UNSPECIFIED`, `segments`, `from_segments`, `octets`, `from_octets`, `as_octets`, classification predicates, `multicast_scope`, `is_ipv4_mapped`, `to_ipv4_mapped`, `to_ipv4`, and `to_canonical`.
- `Ipv6MulticastScope` encodes multicast scope nibbles, including reserved and unassigned values for complete `ff0x::/8` handling.
- Conversion impls connect IP types with `u32`, `u128`, `[u8; 4]`, `[u8; 16]`, `[u16; 8]`, and the umbrella `IpAddr`.
- Formatting impls render IPv4 dotted decimal and IPv6 canonical RFC 5952-style text. A local `DisplayBuffer` is used when formatter width or precision requires padding.
- Bitwise operation impls provide `Not`, `BitAnd`, `BitAndAssign`, `BitOr`, and `BitOrAssign` for owned and borrowed `Ipv4Addr` / `Ipv6Addr` values.

## Control Flow

The umbrella `IpAddr` methods generally match on the enum variant and delegate to `Ipv4Addr` or `Ipv6Addr`. Constructors store canonical byte arrays: IPv4 directly stores octets; IPv6 converts input `u16` segments to big-endian words and transmutes the `[u16; 8]` storage into bytes.

Classification methods are mostly branchless or pattern-based checks over octets or segments. IPv4 predicates implement special ranges such as private, shared, loopback, link-local, documentation, benchmarking, reserved, multicast, broadcast, and global reachability. IPv6 predicates implement unspecified, loopback, multicast, unique-local, unicast link-local, documentation, benchmarking, IPv4-mapped, and global-reachability checks from segment patterns.

IPv6 formatting first checks for IPv4-mapped form and prints `::ffff:<v4>` when present. Otherwise it scans all eight segments, finds the longest zero run, compresses only runs longer than one segment, and writes the remaining segments in lowercase hexadecimal separated by colons. Formatting paths with width or precision first render into a fixed-size `DisplayBuffer`, then call `Formatter::pad`.

Conversions to integer bit forms use big-endian byte conversion so the integer value has the documented address order independent of platform endianness. Ordering compares IPv4 octets directly and IPv6 segments, while mixed `IpAddr` ordering places IPv4 before IPv6 through derived enum ordering and explicit cross-type partial-order impls.

## Dependencies

This file depends on `super::display_buffer::DisplayBuffer`, `crate::fmt::{self, Write}`, `crate::cmp::Ordering`, `crate::hash::{Hash, Hasher}`, `crate::mem::transmute`, and bit operation traits from `crate::ops`. It is also consumed by `net/mod.rs` for public re-exports and by `net/parser.rs` / `net/socket_addr.rs` for parsing and socket composition.

## Integration Points

`ip_addr.rs` is the representation layer used by all `core::net` address parsing and socket address APIs. `parser.rs` constructs `Ipv4Addr`, `Ipv6Addr`, and `IpAddr` through `From` conversions. `socket_addr.rs` stores these IP values and delegates formatting to their `Display` impls. The public `core::net` module re-exports these types so downstream code relies on their exact stable behavior, docs, trait impls, and feature gates.

## Risks

Address classification embeds standards and IANA registry knowledge; changes to ranges can alter user-visible behavior for `is_global` and related predicates. Endianness handling is subtle: `to_bits` / `from_bits` document address-order integer semantics, while hashing intentionally uses native-byte integer conversion for hasher efficiency. IPv6 formatting must preserve RFC 5952 compression rules, including not compressing a single zero segment and preferring the first longest zero run. The `transmute` use for IPv6 construction and segment extraction is safe only because fixed-size byte and word arrays have compatible sizes and explicit endian conversion surrounds it. IPv4-mapped canonicalization can change loopback/global classifications after converting to `IpAddr::V4`, so callers need to opt into that behavior deliberately.

## Test and Build Signals

Build signals include successful `core` compilation across stable and unstable feature gates such as `ip`, `ip_as_octets`, `ip_bits`, `ip_from`, `ip_bitops`, and const trait feature gates. Doctests in the file cover constructors, parsing expectations, classification examples, conversions, IPv4-in-IPv6 conversion, formatting, and bit operations. Strong behavioral tests would include boundary addresses for every special range, IPv6 zero-compression tie cases, IPv4-mapped formatting and canonicalization, endian round trips for `to_bits` / `from_bits`, and borrowed/owned combinations of bitwise operations.
