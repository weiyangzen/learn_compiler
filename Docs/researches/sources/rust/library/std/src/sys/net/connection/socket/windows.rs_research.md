# Research: sources/rust/library/std/src/sys/net/connection/socket/windows.rs

## Purpose
Provides the Windows socket backend for `std::net`, adapting Winsock APIs to the shared socket abstraction expected by cross-platform networking code.

## Important APIs/Data Structures
`Socket(OwnedSocket)` owns a Windows socket handle. `netc` is a BSD-style compatibility shim that redefines address structs and re-exports Winsock constants/functions under names expected by shared code. Main APIs include `new`, `connect`, `connect_timeout`, `accept`, `duplicate`, read/write/peek methods, vectored IO, timeouts, linger, keepalive, nodelay, nonblocking, and raw socket trait implementations.

## Control Flow
Creation calls `WSASocketW` with overlapped and no-inherit flags, falling back when older stacks reject `WSA_FLAG_NO_HANDLE_INHERIT`. Timeout connect toggles nonblocking, handles `WouldBlock`, then uses `select` over write and error fd sets. Reads use `recv` or `WSARecv`; `WSAESHUTDOWN` is mapped to EOF-like success to match Unix behavior. Writes use `WSASend`.

## Dependencies
Depends on `crate::sys::pal::winsock` for startup and error conversion, `crate::sys::c` Windows bindings, Windows raw socket traits, shared socket address conversion, and `sys::dur2timeout`.

## Integration Points
Exports the same `Socket` surface as Unix for the higher-level TCP and UDP implementations. The `netc` shim lets shared address and option code compile against Windows-specific bindings.

## Risks
Flag fallback must preserve handle non-inheritance. `select` readiness is interpreted through fd set counts and `take_error`, so refused connections and timeout paths need platform testing. Buffer lengths are clamped to signed or unsigned Winsock limits. The compatibility structs must remain layout-compatible with the Windows ABI.

## Test/Build Signals
Build requires the `windows_net` unstable gate. Useful signals are Windows std net tests for connect timeout, nonblocking mode, shutdown EOF behavior, vectored IO, socket options, and raw socket conversions.
