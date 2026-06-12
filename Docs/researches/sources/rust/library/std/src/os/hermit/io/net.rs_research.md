# Research: sources/rust/library/std/src/os/hermit/io/net.rs

## Purpose

`sources/rust/library/std/src/os/hermit/io/net.rs` exposes OS-specific networking extension traits for sockets or socket addresses on hermit.

## Important APIs and Data Structures

- Key methods/functions: `as_raw_fd(&self) -> RawFd`, `from_raw_fd(fd: RawFd) -> net::$t`, `into_raw_fd(self) -> RawFd`.
- Local macros: `impl_as_raw_fd!`, `impl_from_raw_fd!`, `impl_into_raw_fd!`.
- Stable API attributes include `stable(feature = "rust1", since = "1.0.0")`, `stable(feature = "from_raw_os", since = "1.1.0")`, `stable(feature = "into_raw_os", since = "1.4.0")`.

## Control Flow

- Public trait methods are implemented for standard networking types and forward through `as_inner()` into the platform socket backend.
- Getter methods query socket options while setter methods pass booleans, durations, C strings, or abstract-address bytes to the sys layer.

## Dependencies

- Direct imports/re-exports include `use crate::net`, `use crate::os::hermit::io::{AsRawFd, FromRawFd, IntoRawFd, OwnedFd, RawFd}`, `use crate::sys::{self, AsInner, FromInner, IntoInner}`.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.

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
