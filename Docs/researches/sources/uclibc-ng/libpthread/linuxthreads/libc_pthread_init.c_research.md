# Research: sources/uclibc-ng/libpthread/linuxthreads/libc_pthread_init.c

## Purpose
Provides the libc-to-libpthread initialization hook that exposes the shared `__libc_multiple_threads` flag and initializes locale state for non-TLS xlocale builds.

## Important APIs/Data Structures
Defines hidden global `__libc_multiple_threads` and function `__libc_pthread_init`. The function returns an `int *` so pthread startup can update libc's multi-thread indicator.

## Control Flow
`__libc_pthread_init` optionally calls `uselocale(LC_GLOBAL_LOCALE)` when xlocale is enabled without TLS, then returns the address of `__libc_multiple_threads`.

## Dependencies
Includes `<locale.h>` and `<string.h>`. It relies on configuration macros `__UCLIBC_HAS_TLS__` and `__UCLIBC_HAS_XLOCALE__`.

## Integration Points
`pthread.c` calls this from `__pthread_initialize_minimal` and later sets `*__libc_multiple_threads_ptr = 1` when the manager starts. Libc internals can use the flag to switch to thread-safe paths.

## Risks
This is a small but central ABI bridge. If the returned pointer or hidden symbol semantics change, libc may fail to notice that threads exist. Locale initialization must match TLS availability.

## Test/Build Signals
Builds should confirm the hidden symbol is present and no duplicate definition appears. Runtime smoke tests should verify libc sees multi-thread mode after `pthread_create`, and non-TLS xlocale builds get a valid current locale.
