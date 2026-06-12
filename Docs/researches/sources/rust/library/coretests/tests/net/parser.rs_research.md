# Research: sources/rust/library/coretests/tests/net/parser.rs

## Purpose
`parser.rs` tests `FromStr` behavior for IP and socket address types with representative valid strings and failure cases.

## Important APIs/Data Structures
- `Ipv4Addr`, `Ipv6Addr`, `IpAddr`, `SocketAddrV4`, `SocketAddrV6`, and `SocketAddr`.
- `FromStr` and `.parse()`.
- Constants define canonical IPv4/IPv6 strings, socket ports, scope IDs, and invalid octal/hex-looking forms.

## Control Flow
Tests parse exact strings into typed addresses, compare against expected constructors, then assert incompatible strings are rejected. IPv4 parsing rejects ports, IPv6 forms, octal, and hex components. IPv6 parsing accepts full, compressed, and embedded-IPv4 forms but rejects socket syntax and octal/hex embedded IPv4. Socket tests require ports and brackets for IPv6. Corner-case tests cover leading/trailing compression and embedded IPv4 placement, while failure cases document inputs that must remain invalid.

## Dependencies
- Depends on `core::net` parser implementations and `core::str::FromStr`.
- Uses only constants in this file; it does not call helpers from `net/mod.rs`.

## Integration Points
- Included by `net/mod.rs`.
- Complements `ip_addr.rs` by focusing on parser dispatch and invalid cross-type inputs.
- Documents parser boundaries between bare IP addresses and socket addresses.

## Risks
- Parser permissiveness is security- and compatibility-sensitive; accepting octal/hex-like IPv4 components would change semantics.
- IPv6 compression and embedded IPv4 grammar are easy to over-accept.
- Scope IDs are tested only for numeric socket-address forms.

## Test/Build Signals
- Passing indicates `FromStr` enforces type-specific grammar and rejects malformed or wrong-kind address strings.
- The file comment notes these tests are good AFL fuzzing candidates, signaling parser fuzz coverage would be valuable.
