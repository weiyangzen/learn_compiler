# Research: sources/rust/library/std/src/net/udp.rs

## Purpose

This file defines the stable public `std::net::UdpSocket` wrapper. It documents UDP semantics, exposes bind/send/receive/connect/socket-option APIs, and delegates platform-specific work to `crate::sys::net::UdpSocket`.

## Important APIs and Data Structures

- `pub struct UdpSocket(net_imp::UdpSocket)` is a newtype over the system socket implementation.
- Core datagram APIs include `bind`, `recv_from`, `peek_from`, `send_to`, `connect`, `send`, `recv`, and `peek`.
- Address inspection and handle management are provided by `peer_addr`, `local_addr`, and `try_clone`.
- Timeout APIs include `set_read_timeout`, `set_write_timeout`, `read_timeout`, and `write_timeout`.
- Socket options include broadcast, multicast loop/TTL, IPv4/IPv6 multicast join/leave, ordinary TTL, `take_error`, and `set_nonblocking`.
- Internal integration traits `AsInner`, `FromInner`, and `IntoInner` expose conversions between the public wrapper and the system backend within `std`.
- `fmt::Debug` delegates to the inner socket.

## Control Flow

Most methods are direct calls to the inner `net_imp::UdpSocket`. `bind` calls the backend bind implementation and wraps the result. `send_to` is the main std-layer control point: it resolves the input through `ToSocketAddrs`, sends to the first yielded address, and returns `InvalidInput` when resolution yields no addresses. `connect` delegates address iteration and last-error behavior to the backend. Timeout and option methods forward values directly and rely on the backend for OS-specific validation.

## Dependencies

The module depends on `crate::fmt`, `crate::io`, `crate::net::{Ipv4Addr, Ipv6Addr, SocketAddr, ToSocketAddrs}`, `crate::sys::{AsInner, FromInner, IntoInner, net as net_imp}`, and `crate::time::Duration`. Its test module is included only for library tests on targets that support these UDP tests, excluding emscripten, WASI preview 1, SGX, Xous, and Trusty.

## Integration Points

`UdpSocket` is the public API that bridges user code to per-target socket implementations. It also participates in platform-specific raw handle traits outside this file, as noted by the comment covering Unix/WASI fd traits and Windows socket traits. Its multicast APIs integrate with IP address types, while `ToSocketAddrs` support ties it to hostname and socket-address resolution.

## Risks

- `send_to` uses only the first resolved address; callers passing multi-address inputs may not get fallback behavior.
- UDP `connect` does not prove that a remote listener exists, so errors can appear only after send/receive operations.
- Timeout error kinds differ by OS, and zero-duration validation is delegated to the backend.
- Multicast behavior can be family-specific; the docs note IPv4 options may not affect IPv6 sockets and vice versa.
- The thin wrapper means behavioral regressions often originate in `crate::sys::net`, but public compatibility still depends on this file preserving signatures, stability attributes, and documented error behavior.

## Test and Build Signals

The adjacent UDP tests exercise binding, connected and unconnected datagram flow, cloning, timeouts, peeking, TTL, and nonblocking mode. Rustdoc examples provide API-level documentation coverage. Build signals include successful compilation of stability attributes and target-gated test inclusion for supported networking targets.
