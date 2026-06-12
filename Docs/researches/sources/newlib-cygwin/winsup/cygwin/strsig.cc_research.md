# Research: sources/newlib-cygwin/winsup/cygwin/strsig.cc

## Purpose
This file defines signal-name and signal-description lookup tables plus helpers for converting between signals and strings and printing `siginfo_t` diagnostics.

## Important APIs/data structures
- `struct sigdesc` stores a signal number, symbolic name, and description.
- `__signals` macro defines the signal table, including aliases such as `SIGABRT`/`SIGIOT`, `SIGCHLD`/`SIGCLD`, `SIGIO`/`SIGPOLL`, and `SIGPWR`/`SIGLOST`.
- Public arrays: `sys_sigabbrev` and `sys_siglist`.
- Exported APIs: `strsignal`, `strtosigno`, and `psiginfo`.

## Control flow
The macro table is expanded three times: once for abbreviations, once for descriptions, and once for the searchable `siglist`. `strsignal` scans `siglist` for the signal number, falls back to an unknown-signal format, writes the result into the current thread's `signamebuf` using `__small_sprintf`, and returns that TLS buffer. `strtosigno` scans by exact symbolic name and returns zero when not found.

`psiginfo` builds a small `iovec` array for optional caller prefix, signal description, signal-specific extra fields, and newline. It formats fault addresses for synchronous fault signals, child pid/status/uid for `SIGCHLD`, generic pid/uid fields for other signals, flushes `stderr`, and writes through `writev`.

## Dependencies
The file depends on Cygwin signal constants, TLS local storage (`_my_tls.locals.signamebuf`), `__small_sprintf`, `snprintf`, `writev`, `stderr`, and `sys/uio.h`.

## Integration points
`strsignal` and the public signal arrays serve libc/POSIX callers and Cygwin diagnostics. `psiginfo` provides signal-reporting output compatible with standard APIs while using Cygwin's signal descriptions and line-ending handling.

## Risks
The lookup is linear but small. `strtosigno` requires exact macro-style names such as `SIGTERM`; it does not normalize case or strip `SIG`. `strsignal` returns a TLS buffer, so callers must copy it if they need stable content across later calls in the same thread. Signal aliases must remain synchronized with Cygwin's signal-number definitions.

## Test/build signals
Tests should cover every defined signal number, aliases, unknown signal formatting, name-to-number lookup, failed lookups, TLS buffer overwrite behavior, and `psiginfo` output for fault signals, `SIGCHLD`, and generic signals. Build signals include `_NSIG`, `SIGRTMIN/MAX`, and TLS local buffer definitions.
