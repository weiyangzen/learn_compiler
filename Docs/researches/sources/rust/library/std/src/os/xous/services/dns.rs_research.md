# Research: sources/rust/library/std/src/os/xous/services/dns.rs

## Purpose
This file defines constants and connection caching for the Xous DNS resolver middleware.

## Important APIs/Data Structures
`DnsLendMut::RawLookup` maps to opcode `6`. `dns_server()` returns a cached `Connection` to `"_DNS Resolver Middleware_"`.

## Control Flow
`dns_server` checks a static `AtomicU32` cache, connects by service name on cache miss, stores the returned connection ID, and returns it.

## Dependencies
It depends on `AtomicU32`, `Ordering::Relaxed`, `Connection`, and `services::connect`.

## Integration Points
Networking/name-resolution code can use `dns_server()` and `DnsLendMut` to issue DNS lookup messages through the generic Xous FFI lending APIs.

## Risks
The service name and opcode are hard-coded protocol values. A missing DNS service causes `unwrap()` to panic. Relaxed caching assumes connection IDs remain valid process-wide.

## Test/Build Signals
Xous runtime tests should verify DNS server lookup and raw lookup opcode compatibility with the middleware service.
