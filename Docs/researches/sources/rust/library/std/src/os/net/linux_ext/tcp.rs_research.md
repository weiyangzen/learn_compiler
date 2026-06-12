# Research: sources/rust/library/std/src/os/net/linux_ext/tcp.rs

## Purpose

`sources/rust/library/std/src/os/net/linux_ext/tcp.rs` exposes OS-specific networking extension traits for sockets or socket addresses on network-extension.

## Important APIs and Data Structures

- Public traits: `TcpStreamExt`.
- Key methods/functions: `set_quickack(&self, quickack: bool) -> io::Result<()>`, `quickack(&self) -> io::Result<bool>`, `set_deferaccept(&self, accept: Duration) -> io::Result<()>`, `deferaccept(&self) -> io::Result<Duration>`.
- Unstable gates appear in this file: `unstable(feature = "tcp_deferaccept", issue = "119639")`.
- Stable API attributes include `stable(feature = "tcp_quickack", since = "1.89.0")`.

## Control Flow

- Public trait methods are implemented for standard networking types and forward through `as_inner()` into the platform socket backend.
- Getter methods query socket options while setter methods pass booleans, durations, C strings, or abstract-address bytes to the sys layer.

## Dependencies

- Direct imports/re-exports include `use crate::sealed::Sealed`, `use crate::sys::AsInner`, `use crate::time::Duration`, `use crate::{io, net}`.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.
- Extension traits are sealed with `crate::sealed::Sealed`, limiting external implementations.
- Conditional compilation gates include `cfg(target_os = "linux")`, `cfg(target_os = "android")`.

## Integration Points

- Integrates with `std::os::unix::net` socket wrappers and `crate::sys::net` socket-option implementations.
- Feeds platform modules such as `std::os::linux::net`, `std::os::android::net`, FreeBSD, NetBSD, and illumos networking APIs.

## Risks

- Socket option names and semantics vary by OS; exposing the wrong option on a target can compile but behave incorrectly.
- Sealed extension traits intentionally restrict implementations to standard socket types, so trait coverage must include every intended std socket wrapper.
- Ancillary data, credentials, accept filters, abstract addresses, and TCP options require target runtime tests because the API mostly delegates to syscalls.

## Test and Build Signals

- Signals include target-gated socket-option tests, compile checks for `UnixDatagram`, `UnixStream`, or `TcpStream` implementations, and runtime assertions against getsockopt/setsockopt behavior.
- The included linux extension tests exercise `TCP_QUICKACK` and `TCP_DEFER_ACCEPT` behavior where the target supports those options.
