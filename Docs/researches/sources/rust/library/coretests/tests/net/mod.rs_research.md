# Research: sources/rust/library/coretests/tests/net/mod.rs

## Purpose
`net/mod.rs` is the module root for `core::net` tests and provides small socket-address helper constructors.

## Important APIs/Data Structures
- Imports `Ipv4Addr`, `Ipv6Addr`, `SocketAddr`, `SocketAddrV4`, and `SocketAddrV6`.
- Declares child modules `ip_addr`, `parser`, and `socket_addr`.
- `sa4(a, p)` wraps `SocketAddrV4::new(a, p)` in `SocketAddr::V4`.
- `sa6(a, p)` wraps `SocketAddrV6::new(a, p, 0, 0)` in `SocketAddr::V6`.

## Control Flow
There is no test body in this file. Compilation enters the child modules through `mod` declarations. The helper functions are called by tests that need concise expected `SocketAddr` values.

## Dependencies
- Depends only on `core::net` address types.
- Child modules depend on this file for module inclusion and, in `ip_addr.rs`, for `sa4` and `sa6`.

## Integration Points
- Serves as the integration point for all listed net tests.
- Normalizes expected socket construction so parser and formatter tests can compare enum-valued `SocketAddr` instances.

## Risks
- `sa6` intentionally sets flowinfo and scope ID to zero; tests using it assume those defaults.
- Changing helper behavior would affect expected values in child tests.

## Test/Build Signals
- Build success confirms the child module tree is wired correctly.
- Runtime signals come from `ip_addr`, `parser`, and `socket_addr` tests rather than this file directly.
