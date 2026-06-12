# Research: sources/rust/library/std/src/sys/net/connection/socket/unix.rs

## Purpose
Implements the Unix-family socket primitive used by higher `std::net` TCP, UDP, and resolver code. It wraps a `FileDesc`, exposes libc-compatible socket operations, and normalizes platform differences such as close-on-exec, SIGPIPE suppression, timeout handling, and resolver error reporting.

## Important APIs/Data Structures
`Socket(FileDesc)` is the central owned socket wrapper. Public helpers include `init`, `cvt_gai`, `Socket::new`, `new_pair`, `connect`, `connect_timeout`, `accept`, read/write/peek methods, socket option setters/getters, and raw fd conversion traits. `wrlen_t` aliases `size_t`, `netc` re-exports `libc`, and `cvt`/`cvt_r` are re-exported from `crate::sys`.

## Control Flow
Socket creation uses `SOCK_CLOEXEC` atomically on supported targets, then falls back to `set_cloexec`. `connect_timeout` temporarily enables nonblocking mode, starts `connect`, polls for writability, and inspects `SO_ERROR` on error readiness. IO methods delegate to `recv`, `recvfrom`, `FileDesc` vector IO, or `sendmsg`/`recvmsg` where available. Option APIs marshal Rust booleans and `Duration` values into `setsockopt`/`getsockopt`.

## Dependencies
Depends on `libc`, `FileDesc`, `crate::sys::net::{getsockopt, setsockopt}`, raw fd traits, `socket_addr_to_c`, `socket_addr_from_c`, and platform cfg branches.

## Integration Points
This file is the Unix backend for the shared socket module and feeds `TcpStream`, `TcpListener`, `UdpSocket`, and DNS lookup code through common socket address conversion and fd ownership traits.

## Risks
Behavior depends heavily on target cfgs: close-on-exec races, VxWorks poll semantics, Cygwin linger layout, Apple `SO_LINGER_SEC`, and glibc resolver caching all have custom branches. Timeout conversion clamps values and rejects zero durations. Unsafe `recvfrom` and address decoding rely on libc filling the provided storage correctly.

## Test/Build Signals
Build coverage comes from compiling target-specific cfgs. Runtime signals include std net tests around connect timeout, socket options, fd conversion, DNS failure messages, and platform-specific options such as `TCP_QUICKACK`, `SO_PASSCRED`, and accept filters.
