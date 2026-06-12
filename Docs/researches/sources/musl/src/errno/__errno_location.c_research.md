# Research: sources/musl/src/errno/__errno_location.c

## Purpose
Returns the address of the calling thread's `errno` storage, using the current pthread structure when available.

## Important APIs/Data Structures
The primary C symbols defined here are `__errno_location`. Weak aliases visible in the source are `__errno_location, ___errno_location`. Important compile-time helpers/macros are none visible in this file. The file has 10 source lines, so its build footprint is small within this subset.

## Control Flow
The control path is compact and local to this file: inputs are validated, constants or private state are consulted, and the result is returned or forwarded to lower-level helpers. Notable calls include `weak_alias`.

## Dependencies
Direct includes: `errno.h`, `pthread_impl.h`. It relies on pthread internals for thread or TLS state.

## Integration Points
Integrates with ABI compatibility through weak aliases: `__errno_location, ___errno_location`. The report is based only on this assigned source file's visible implementation and include list.

## Risks
The main risk is ABI drift: small changes to exported names, hidden declarations, constants, or errno behavior can affect many libc callers.

## Test/Build Signals
Run strerror/errno tests for known numbers, unknown fallback, locale wrapper aliases, and thread-local errno isolation.
