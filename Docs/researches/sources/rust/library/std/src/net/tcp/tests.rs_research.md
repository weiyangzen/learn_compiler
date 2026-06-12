# Research: sources/rust/library/std/src/net/tcp/tests.rs

## Purpose

This file is the `std::net` TCP regression and smoke-test suite for `TcpListener` and `TcpStream`. It validates binding, connecting, listener acceptance, stream reads and writes, clone behavior, shutdown semantics, timeouts, socket options, debug formatting, nonblocking mode, and peek behavior across loopback IPv4 and IPv6 addresses.

## Important APIs and Data Structures

- `TcpListener` is tested through `bind`, `accept`, `incoming`, `try_clone`, `local_addr`, `set_ttl`, `ttl`, and `set_nonblocking`.
- `TcpStream` is tested through `connect`, `connect_timeout`, `read`, `read_exact`, `read_buf`, `write`, `write_all`, vectored I/O, `try_clone`, `shutdown`, `peer_addr`, timeout accessors, `linger`, `keepalive`, `nodelay`, `ttl`, `set_nonblocking`, and `peek`.
- `SocketAddr`, `Shutdown`, `ErrorKind`, `BorrowedBuf`, `MaybeUninit`, `IoSlice`, and `IoSliceMut` support address selection, error assertions, uninitialized-buffer read coverage, and vectored I/O coverage.
- The local helper macro `t!` unwraps `io::Result` values with an expression-specific panic message.
- `each_ip` runs most tests against both `next_test_ip4()` and `next_test_ip6()` from `crate::net::test`.

## Control Flow

The tests generally bind a listener on a fresh loopback port, spawn one or more threads for the peer side, then coordinate completion with `mpsc::channel` where ordering matters. Serial tests use `incoming().take(max)` to accept known connection counts. Interleaved tests recursively spawn client connections before writing to stress scheduling and accept ordering. Clone tests duplicate streams or listeners and verify that reads, writes, shutdown state, and concurrent accepts operate on shared underlying sockets. Timeout tests set socket options, perform blocking reads, and assert elapsed time is long enough to show the timeout path was exercised.

## Dependencies

The file depends on `crate::io::prelude::*`, `crate::io` buffer/vector types, `crate::net::*`, `crate::net::test`, `crate::sync::mpsc`, `crate::thread`, and `crate::time`. Platform-specific debug rendering depends on `AsRawFd` or Windows raw sockets. Several tests are gated or ignored for `wasi`, `sgx`, Windows, OpenBSD/NetBSD/VxWorks/NTO timeout behavior, and target-specific unsupported options.

## Integration Points

These tests integrate the public TCP API with the platform socket backend. They also validate shared contracts used by higher-level users: EOF after peer close, partial reads, vectored I/O fallbacks, shutdown propagation across cloned handles, listener clone accept behavior, timeout error-kind portability, and debug output containing the address plus platform handle label (`fd` or `socket`).

## Risks

- Tests use fixed ports allocated by a process-local counter, so concurrent external use of the same range can cause flakes.
- Error kinds are intentionally broad in several cases because OSes differ; narrowing them can break supported targets.
- Timing assertions require elapsed time over 400 ms for one-second timeouts, which may still be sensitive to overloaded builders.
- Shutdown wakeup behavior is platform-specific and explicitly ignored on Windows.
- Vectored I/O tests allow partial backend support, so they prove compatibility but not necessarily full scatter/gather behavior.

## Test and Build Signals

The primary signal is the Rust library test harness for `std::net` TCP tests on targets where networking and threads are available. `cfg_attr` gates are important build signals: a target may compile the test but skip execution when threads, timeouts, linger, or SGX behavior are unsupported. Passing this file indicates TCP API behavior remains compatible across loopback IPv4/IPv6, common socket options, and platform-specific error mapping.
