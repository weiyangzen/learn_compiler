# Research: sources/newlib-cygwin/newlib/libc/errno/errno.c

## Purpose
This file provides errno storage access for newlib. Depending on configuration, it either defines a thread-local errno integer or exposes `__errno()` to return the address of errno within the current reentrancy structure.

## Important APIs/data structures
- `_Thread_local int _tls_errno` is defined when `_REENT_THREAD_LOCAL` is enabled.
- `int *__errno(void)` is defined when `_REENT_THREAD_LOCAL` is not enabled and `_REENT_ONLY` is not defined.
- `_REENT` identifies the current reentrancy structure.
- `_REENT_ERRNO(_REENT)` is the errno field inside that structure.

## Control flow
All behavior is selected at compile time. In `_REENT_THREAD_LOCAL` builds, the file emits the `_tls_errno` definition and no `__errno` function. Otherwise, if public non-reentrant interfaces are enabled, `__errno()` returns the address of the current reentrant errno slot.

## Dependencies
The file includes `<errno.h>` and `<reent.h>`. It depends on newlib's reentrancy macros and on the C compiler's support for `_Thread_local` when `_REENT_THREAD_LOCAL` is selected.

## Integration points
The macro `errno` from `<errno.h>` relies on this storage model. In the reentrant-structure mode, callers use `__errno()` to obtain the assignable errno address. In thread-local mode, consumers are expected to use `_tls_errno` through the errno macro machinery.

## Risks
Configuration mismatches are the primary risk: code expecting `__errno` will fail if `_REENT_THREAD_LOCAL` removes it, while code expecting TLS storage requires `_tls_errno`. `_REENT_ONLY` suppresses the public accessor, so callers must use reentrant APIs directly. Thread-local support also depends on compiler and target runtime capabilities.

## Test/build signals
Build tests should compile configurations for `_REENT_THREAD_LOCAL`, `_REENT_ONLY`, and the default public accessor mode. Runtime or link tests should confirm that assigning through `errno` updates the expected per-thread or per-reent storage and that `__errno` is present only in the intended configuration.
