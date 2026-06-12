# Research: sources/valgrind/memcheck/tests/amd64-solaris/scalar.c

## Purpose
Basic Solaris amd64 syscall scalar test for `SYS_lwp_private`.

## Important APIs/Data Structures
Includes `scalar.h`, uses `malloc`-derived undefined global `x0`, `GO`, `SY`, `FAIL`, and constants `_LWP_GETPRIVATE` and `_LWP_FSBASE` from `<sys/lwp.h>`.

## Control Flow
Main initializes `x0` from uninitialized heap memory, emits a test header for `SYS_lwp_private`, calls it with undefined scalar arguments and a bad pointer, asserts failure, and exits.

## Dependencies
Depends on Solaris syscall constants, the shared Solaris scalar helper header, and Memcheck syscall checking.

## Integration Points
Built by `amd64-solaris/Makefile.am` with include path `-I../solaris` and expected stderr comparison.

## Risks
The test is specific to Solaris LWP private syscall semantics and amd64 TLS/private register behavior.

## Test/Build Signals
Passing signal is expected scalar/memory diagnostics for `SYS_lwp_private` and assertion completion.
