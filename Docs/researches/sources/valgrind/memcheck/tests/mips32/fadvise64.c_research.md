# Research: sources/valgrind/memcheck/tests/mips32/fadvise64.c

## Purpose
Checks MIPS32 handling of `posix_fadvise`/fadvise64 arguments, especially uninitialized offsets, lengths, and advice values.

## Important APIs/data structures
Uses `posix_fadvise`, `POSIX_FADV_NORMAL`, `EBADF`, uninitialized local `x`, and constant `BAD_FD`.

## Control flow
Calls `posix_fadvise` four times with `x` placed in each argument position of interest, then calls it with fixed invalid fd and valid remaining arguments and verifies `EBADF`.

## Dependencies
Depends on fcntl declarations and MIPS32 libc/syscall ABI behavior.

## Integration points
Exercises Memcheck syscall argument checking for the fadvise64 ABI on MIPS32.

## Risks
Compiler warnings about `x` are intentionally suppressed by the Makefile. Kernel/libc return behavior must map bad fd to `EBADF`.

## Test/build signals
Unexpected final return value is printed to stderr; Memcheck should report uninitialized argument uses for the first calls.
