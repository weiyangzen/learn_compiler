# Research: sources/uclibc-ng/libc/misc/internals/h_errno.c

## Purpose
`h_errno.c` defines resolver error storage for TLS and non-TLS builds.

## Important APIs/Data Structures
- TLS builds define `__thread int h_errno`.
- TLS builds also define hidden alias `__libc_h_errno` to `h_errno`.
- Non-TLS builds define global `int h_errno = 0` and optionally `strong_alias(h_errno,_h_errno)` for threaded builds.

## Control Flow
The file contains compile-time storage selection only. Resolver APIs and startup code access this storage directly or through `__h_errno_location`.

## Dependencies
- `<features.h>` and `<netdb.h>`.
- Configuration symbols `__UCLIBC_HAS_TLS__` and `__UCLIBC_HAS_THREADS__`.
- The listed `__h_errno_location.c` accessor.

## Integration Points
- Provides resolver error state required by network database functions.
- Hidden alias supports internal libc references in TLS mode.
- Startup clears the value before application main through the accessor.

## Risks
- Incorrect TLS/global selection can leak resolver errors across threads.
- The hidden alias must track the main symbol exactly.
- Non-TLS threaded aliases must match ABI expectations.

## Test/Build Signals
- TLS builds should provide thread-local `h_errno` and hidden `__libc_h_errno` alias.
- Non-TLS builds should provide a global zero-initialized object.
- Resolver tests should verify independent error state in TLS/threaded configurations.
