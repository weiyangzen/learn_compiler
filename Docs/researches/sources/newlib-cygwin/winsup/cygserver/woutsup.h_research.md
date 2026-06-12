# Research: sources/newlib-cygwin/winsup/cygserver/woutsup.h

## Purpose
`woutsup.h` is the common compatibility precompiled-style header for Cygwin code compiled outside the DLL, especially cygserver. It sets Windows target/version assumptions, includes common support headers, and maps familiar Cygwin debug/log helpers to cygserver logging.

## Important APIs/Data Structures
The header defines `_MT_SAFE`, enforces that it is not used under `__INSIDE_CYGWIN__`, defines `fallthrough`, ensures `_WIN32_WINNT >= 0x0500`, declares `GetLastError`, declares external `cygserver_running`, defines `SIGHANDLE`, and maps `debug_printf`, `syscall_printf`, and `system_printf`.

## Control Flow
`SIGHANDLE(SIG)` expands to a `sigaction` installation block using a local `handle_signal` function expected in the including translation unit. Logging macros redirect Cygwin-style printf calls to `debug` or `log` with appropriate levels.

## Dependencies
It includes `winlean.h`, `bsd_helper.h`, `bsd_log.h`, and `bsd_mutex.h`. It assumes POSIX signal types and errno/string helpers are available where `SIGHANDLE` is expanded.

## Integration Points
Most cygserver `.cc` files include this header first under `__OUTSIDE_CYGWIN__`. It unifies the outside-DLL environment for request adapters, transport, process cache, and BSD-derived IPC code.

## Risks
The `SIGHANDLE` macro depends on names in local scope and can be surprising if reused elsewhere. The header-level `_WIN32_WINNT` override affects all included Windows declarations. Logging macro behavior differs from inside-DLL tracing semantics.

## Test/Build Signals
Server-side compilation is the primary signal. Runtime signs include successful signal handler installation in `cygserver.cc` and expected debug/syscall/system logging from outside-DLL sources.
