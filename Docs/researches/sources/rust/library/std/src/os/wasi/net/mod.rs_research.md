# Research: sources/rust/library/std/src/os/wasi/net/mod.rs

## Purpose
This file provides WASI p1 networking extension functionality for `TcpListener`.

## Important APIs/Data Structures
`TcpListenerExt` defines `sock_accept(&self, flags: u16) -> io::Result<u32>`, corresponding to the WASI `sock_accept` syscall.

## Control Flow
The implementation gets the listener's raw fd through `AsRawFd`, casts it to `wasip1::Fd`, calls unsafe `wasip1::sock_accept`, and maps WASI errors into `io::Error` with `err2io`.

## Dependencies
It depends on `crate::net::TcpListener`, `crate::os::fd::AsRawFd`, `crate::sys::err2io`, and `wasip1`.

## Integration Points
The module is exported only from `std::os::wasi::net` under p1. It gives WASI code direct access to accept flags not exposed by portable `std::net`.

## Risks
The return type is a raw descriptor number; callers must transfer it into an owned descriptor safely. Flag values are passed directly to WASI and can change blocking/inheritance behavior.

## Test/Build Signals
WASI p1 networking tests should verify accept success and error mapping. p2 builds should not expose this module through `std::os::wasi`.
