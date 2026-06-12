# Research: sources/rust/library/coretests/tests/net/ip_addr.rs

## Purpose
`ip_addr.rs` validates `core::net` IP address parsing, formatting, conversions, property classification, const usability, comparison, and structural matching.

## Important APIs/Data Structures
- `IpAddr`, `Ipv4Addr`, `Ipv6Addr`, `Ipv6MulticastScope`, `SocketAddr`, `SocketAddrV4`, and `SocketAddrV6`.
- `FromStr`, `to_string`, `format!`, `from_octets`, `from_segments`, integer conversions, and IP property predicates.
- Helper constructors `sa4` and `sa6` imported from `net/mod.rs`.

## Control Flow
The file starts with parse tests for valid and invalid IPv4, IPv6, IPv4-in-IPv6, and socket address strings. Formatting tests check canonical IPv4/IPv6 rendering, width alignment, debug formatting, zero-compression choices, and IPv4-mapped output. Conversion tests cover IPv4-to-IPv6 mapped/compatible addresses, IPv6-to-IPv4 extraction, integer round trips, constructors, octets, and segments. Property tests use local bitmask macros to verify address classifications for IPv4, IPv6, and `IpAddr`. Final tests cover ordering, `is_ipv4`/`is_ipv6`, const method calls, and pattern matching on constants.

## Dependencies
- Depends on `core::net` and `core::str::FromStr`.
- Uses local `sa4`/`sa6` helpers from the surrounding `net` module.
- Encodes current special-purpose address classification rules.

## Integration Points
- Included through `net/mod.rs`.
- Provides broad regression coverage for IP address APIs used by socket address parsing and formatting tests.
- Const tests ensure the same APIs are usable during compile-time evaluation.

## Risks
- Global/private/documentation/benchmarking/reserved classification is policy-sensitive and can change with standards updates.
- Canonical IPv6 formatting rules are exact, including longest-zero-run tie behavior.
- Invalid parse tests reject octal/hex-looking IPv4 components and malformed bracket/port forms.

## Test/Build Signals
- Passing indicates parsing, formatting, classification, conversions, ordering, and const IP methods agree with the expected `core::net` contract.
- Failures usually identify either parser permissiveness, classification drift, or formatting canonicalization regressions.
