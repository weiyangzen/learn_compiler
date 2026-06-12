# Research: sources/rust/library/std/src/sys/net/connection/mod.rs

## Purpose
This module selects the target-specific network connection implementation and provides shared address-iteration helpers.

## Important APIs/Data Structures
It conditionally re-exports `socket`, `sgx`, `wasip1`, `motor`, `xous`, `uefi`, or `unsupported` implementations. Shared helpers are `each_addr` and default `lookup_host_string`.

## Control Flow
`cfg_select!` chooses a networking backend. `each_addr` iterates `ToSocketAddrs`, calls a provided closure for each address, returns the first success, or returns the last error/`NO_ADDRESSES`. `lookup_host_string` parses a `host:port` string by `rsplit_once(':')`, parses the port, and calls `sys::net::lookup_host`.

## Dependencies
It depends on `crate::net::ToSocketAddrs`, `crate::net::SocketAddr`, and `crate::io`.

## Integration Points
Higher-level `std::net` types use the exported backend types/functions. Socket-based implementations import `each_addr`; SGX overrides hostname handling with its own special helper.

## Risks
Cfg selection must distinguish WASI preview variants and specialized targets. The default `lookup_host_string` is simplistic for bracketed IPv6-style strings unless upstream parsing has already normalized them.

## Test/Build Signals
Target networking builds and tests for `TcpStream::connect`, bind retry behavior, and string address parsing validate this module.
