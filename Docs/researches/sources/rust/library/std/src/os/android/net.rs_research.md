# Research: sources/rust/library/std/src/os/android/net.rs

## Purpose

This file exposes Android-specific networking extension traits. The actual implementations are shared with Linux extension modules.

## Important APIs and Data Structures

- `SocketAddrExt` is re-exported from `crate::os::net::linux_ext::addr` for Unix socket abstract-address support.
- `UnixSocketExt` is re-exported from `crate::os::net::linux_ext::socket` under unstable feature `unix_socket_ancillary_data`.
- `TcpStreamExt` is re-exported from `crate::os::net::linux_ext::tcp` for TCP quick-ack support.

## Control Flow

There is no runtime control flow. The module is a public re-export layer that maps Android's OS namespace to Linux-style networking extension traits.

## Dependencies

The file depends on `crate::os::net::linux_ext::{addr, socket, tcp}`. Stability attributes encode which traits are stable and which remain feature-gated.

## Integration Points

Android users access these traits through `std::os::android::net`. The module integrates Android with shared Linux socket extension implementations, reflecting Android's Linux-kernel socket feature set for abstract Unix addresses, ancillary data APIs, and TCP quickack.

## Risks

- Android support for Linux socket features can vary by API level or kernel configuration.
- Re-exporting Linux extension traits assumes semantics are compatible enough for Android.
- `UnixSocketExt` is unstable, so feature-gating and issue tracking must remain correct.
- Public re-export paths are API surface; moving traits without preserving aliases would break users.

## Test and Build Signals

Compile tests for Android targets verify that the Linux extension traits are available and visible through the Android namespace. Runtime socket tests for abstract addresses, ancillary data, and TCP quickack would provide stronger platform validation.
