# Research: sources/rust/library/std/src/net/udp/tests.rs

## Purpose

This file tests `UdpSocket` behavior for binding, datagram send/receive, peer and local addresses, cloning, debug output, timeouts, connected UDP, peeking, TTL, and nonblocking mode.

## Important APIs and Data Structures

- `UdpSocket` methods under test include `bind`, `send_to`, `recv_from`, `local_addr`, `peer_addr`, `connect`, `send`, `recv`, `peek`, `peek_from`, `try_clone`, timeout accessors, `set_ttl`, `ttl`, and `set_nonblocking`.
- `each_ip` supplies paired server/client loopback addresses for IPv4 and IPv6 using `next_test_ip4` and `next_test_ip6`.
- `compare_ignore_zoneid` accounts for platform differences in IPv6 scope IDs.
- `t!` unwraps `io::Result` with expression context.
- `mpsc::channel`, `thread`, `Duration`, and `Instant` coordinate concurrent datagram exchange and timeout assertions.

## Control Flow

The smoke test starts a client thread, synchronizes startup through channels, sends one-byte payloads, then validates received data and source address. Clone tests create multiple owned handles to the same socket and verify shared receive/write behavior. Timeout tests set socket options, run blocking receives until a non-`Interrupted` error appears, and accept either `WouldBlock` or `TimedOut`. Connected UDP tests bind to a local address, connect to itself, send data, and verify `recv`/`peek` semantics. Peeking tests call `peek` or `peek_from` multiple times before consuming the datagram with `recv` or `recv_from`.

## Dependencies

The file depends on `crate::net::*`, `crate::net::test`, `crate::io::ErrorKind`, `crate::sync::mpsc`, `crate::thread`, and `crate::time`. Several tests are ignored on WASI where threads, timeouts, or peek operations are unsupported. Timeout rounding issues on OpenBSD/NetBSD and `SO_SNDTIMEO` behavior on VxWorks/NTO also affect execution through `cfg_attr`.

## Integration Points

These tests validate the public `UdpSocket` wrapper against the platform UDP backend. They also verify the debug implementation format by inspecting the inner raw socket value, which ties the test to platform handle naming (`fd` versus `socket`). The IPv6 comparison helper integrates with address normalization needed by loopback UDP tests.

## Risks

- UDP delivery is unreliable by protocol, so tests use loopback and synchronization to reduce but not eliminate environment-related flakes.
- Fixed test ports can conflict with external processes.
- Timeout tests depend on wall-clock time and tolerate multiple OS error kinds.
- `udp_clone_two_write` accepts either clone write succeeding before synchronization or being skipped after an error, which reflects real socket behavior but limits the strength of the assertion.
- Debug-format assertions are intentionally exact and can fail on cosmetic changes to `UdpSocket` formatting.

## Test and Build Signals

This file is itself the test signal for `std::net::UdpSocket`. Passing it on a target indicates loopback UDP operations, clone semantics, timeout mapping, peek support, TTL, and nonblocking behavior match the expected public API contract. Skipped tests also provide target capability signals through their `cfg_attr` annotations.
