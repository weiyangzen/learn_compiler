# Research: sources/rust/library/std/src/os/freebsd/net.rs

## Purpose

`sources/rust/library/std/src/os/freebsd/net.rs` exposes OS-specific networking extension traits for sockets or socket addresses on freebsd.

## Important APIs and Data Structures

- Public traits: `UnixSocketExt`.
- Key methods/functions: `local_creds_persistent(&self) -> io::Result<bool>`, `set_local_creds_persistent(&self, local_creds_persistent: bool) -> io::Result<()>`, `acceptfilter(&self) -> io::Result<&CStr>`, `set_acceptfilter(&self, name: &CStr) -> io::Result<()>`.
- Unstable gates appear in this file: `unstable(feature = "unix_socket_ancillary_data", issue = "76915")`, `unstable(feature = "acceptfilter", issue = "121891")`.

## Control Flow

- Public trait methods are implemented for standard networking types and forward through `as_inner()` into the platform socket backend.
- Getter methods query socket options while setter methods pass booleans, durations, C strings, or abstract-address bytes to the sys layer.

## Dependencies

- Direct imports/re-exports include `use crate::ffi::CStr`, `use crate::io`, `use crate::os::unix::net`, `use crate::sealed::Sealed`, `use crate::sys::AsInner`.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.
- Extension traits are sealed with `crate::sealed::Sealed`, limiting external implementations.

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
