# Research: sources/valgrind/memcheck/tests/x86-linux/scalar_openat2.c

## Purpose
This test covers the newer Linux `openat2` syscall for x86 scalar/memory argument checking, separated from the historical scalar sweep.

## Important APIs and Data Structures
It uses `scalar.h`, `../../memcheck.h`, and raw syscall `__NR_openat2`. The test value `x0` is an uninitialised heap-derived zero. The syscall is invoked as `openat2(x0, x0+1, x0+1, x0)`, targeting four scalar diagnostics and two bad-memory diagnostics.

## Control Flow
`main` creates `x0`, prints a `GO` header with expected `4s 2m`, invokes the syscall, and asserts failure via `FAIL`.

## Dependencies
It depends on Linux exposing syscall number 337 in Valgrind's x86 syscall constants and on the raw kernel ABI for `openat2`.

## Integration Points
The file extends the scalar test family for a syscall not present in older generated lists. Its expected stderr integrates with Memcheck's syscall wrapper diagnostics.

## Risks
Older kernels may not implement `openat2`, causing `ENOSYS` but still satisfying the coarse failure assertion. Diagnostic counts can change if Valgrind's pre-wrapper learns different argument validation behavior.

## Test/Build Signals
Passing behavior is a clean failed syscall assertion plus a Memcheck section headed `__NR_openat2` with expected scalar and addressability reports.
