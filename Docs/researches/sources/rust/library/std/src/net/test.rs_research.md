# Research: sources/rust/library/std/src/net/test.rs

## Purpose

This file provides shared helpers for `std::net` tests. It centralizes loopback address generation, socket-address construction, `ToSocketAddrs` collection, and comparison logic for IPv6 addresses where platform zone identifiers may differ.

## Important APIs and Data Structures

- `static PORT: AtomicUsize` assigns unique test ports within the current test process.
- `BASE_PORT: u16 = 19600` anchors the generated port range.
- `next_test_ip4()` returns `127.0.0.1:<port>` as `SocketAddr::V4`.
- `next_test_ip6()` returns `[::1]:<port>` as `SocketAddr::V6` with zero flowinfo and scope id.
- `sa4` and `sa6` construct `SocketAddr` values from explicit IP and port inputs.
- `tsa` converts any `ToSocketAddrs` input into a collected `Vec<SocketAddr>` or an error string.
- `compare_ignore_zoneid` compares IPv6 addresses by segments, flowinfo, and port while ignoring scope id; non-IPv6 addresses use direct equality.

## Control Flow

Port selection is monotonic within the process: each `next_test_ip*` call uses `fetch_add(1, Ordering::Relaxed)` and adds the result to `BASE_PORT`. Address constructors are simple wrappers around `SocketAddrV4::new` and `SocketAddrV6::new`. `tsa` runs `to_socket_addrs`, collects the iterator on success, and stringifies the error on failure. `compare_ignore_zoneid` pattern-matches address families and applies specialized IPv6 comparison only when both inputs are IPv6.

## Dependencies

The file depends on `crate::net` address types and `ToSocketAddrs`, plus `crate::sync::atomic`. It imports `crate::env` but suppresses warnings because this helper is not used on all targets such as emscripten.

## Integration Points

TCP, UDP, IP address, socket address, and hostname tests use this module to avoid hardcoding ports in every test. The generated loopback addresses are the foundation for same-process networking tests. `compare_ignore_zoneid` is specifically important for UDP source-address checks on IPv6, where received scope IDs can be target-dependent.

## Risks

- The fixed base port can collide with unrelated processes on the host.
- The `AtomicUsize` counter can eventually wrap through `u16` truncation in extremely large test runs, although normal library test execution stays far below that.
- `Ordering::Relaxed` is correct for unique increments but gives no synchronization semantics beyond atomicity; tests must not infer ordering from port values.
- Ignoring IPv6 zone IDs is appropriate for loopback-oriented tests, but it would hide meaningful scope differences in tests that actually exercise scoped addresses.

## Test and Build Signals

This file is helper infrastructure rather than a standalone test. Strong signals are compile success on targets that include `std::net` tests and downstream pass/fail results from TCP and UDP test files using these helpers. The `#![allow(warnings)]` attribute is itself a portability signal: the module can be compiled in configurations where not every import or helper is used.
