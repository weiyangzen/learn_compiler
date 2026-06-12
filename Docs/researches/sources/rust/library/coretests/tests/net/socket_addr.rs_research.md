# Research: sources/rust/library/coretests/tests/net/socket_addr.rs

## Purpose
`socket_addr.rs` validates socket address formatting, mutation, kind checks, ordering, and formatting flags.

## Important APIs/Data Structures
- `SocketAddr`, `SocketAddrV4`, `SocketAddrV6`, `IpAddr`, `Ipv4Addr`, and `Ipv6Addr`.
- Constructors, accessors, mutators: `new`, `ip`, `set_ip`, `port`, `set_port`, `flowinfo`, `set_flowinfo`, `scope_id`, and `set_scope_id`.
- Formatting through `to_string` and `format!`.

## Control Flow
Initial tests assert canonical IPv4 and IPv6 socket address strings, including shortest/longest forms, IPv4-mapped IPv6 output, scope IDs, and alignment padding. Mutation tests update IPs, ports, flowinfo, and scope IDs on both concrete socket types and the `SocketAddr` enum. Kind tests check `is_ipv4`/`is_ipv6`. Formatting tests exercise left, right, center alignment and precision truncation. The comparison test orders addresses by address, port, scope ID, and flowinfo, including enum comparisons.

## Dependencies
- Depends on `core::net` socket and IP address types.
- Uses parsing from string literals for comparison fixtures.

## Integration Points
- Included by `net/mod.rs`.
- Cross-checks socket formatting with IP formatting behavior covered by `ip_addr.rs`.
- Ensures enum-level mutation preserves or switches variants correctly when setting a different-family IP.

## Risks
- Formatting assertions are exact, including brackets, scope syntax, width padding, and precision truncation.
- Ordering semantics include IPv6 scope ID and flowinfo, so changing derived/comparison logic would surface here.
- `SocketAddr::set_ip` can switch enum variants, which is an important behavior boundary.

## Test/Build Signals
- Passing indicates socket address APIs preserve expected mutation, formatting, and ordering contracts.
- Failures identify display canonicalization, enum mutation, or comparison regressions.
