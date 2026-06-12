# Research: sources/uclibc-ng/libpthread/nptl/cleanup_compat.c

## Purpose
Implements NPTL helper code for cleanup_compat.

## Important APIs/Data Structures
Important APIs/data include `_pthread_cleanup_push`, `_pthread_cleanup_pop`. Additional referenced symbols include `_pthread_cleanup_push`, `_pthread_cleanup_pop`, `_pthread_cleanup_buffer`, `pthread`.

## Control Flow
The implementation operates on current-thread descriptor state, TLS variables, cleanup frames, or small hook functions depending on the helper. Key calls/macros observed: `THREAD_GETMEM`, `THREAD_SETMEM`.

## Dependencies
Depends on NPTL private headers such as `pthreadP.h` or `tls.h`, thread descriptor layout, hidden-symbol machinery, and libc support code selected by the build.

## Integration Points
Integrated into NPTL cancellation, cleanup, errno/resolver, debugger event, or libc-helper paths as selected by `Makefile.in`.

## Risks
These helpers are small but ABI-sensitive: cancellation bits, cleanup frame layout, TLS variables, and hidden symbol definitions must match the rest of NPTL.

## Test/Build Signals
Build with NPTL per-file CFLAGS from `Makefile.in`; run focused tests for cancellation cleanup, errno/h_errno isolation, and debugger hook presence as appropriate.
