# Research: sources/valgrind/memcheck/tests/mips64/fadvise64.c

## Purpose
Checks MIPS64 fadvise64/`posix_fadvise` syscall argument validation with uninitialized values.

## Important APIs/data structures
Uses `posix_fadvise`, `POSIX_FADV_NORMAL`, `EBADF`, `BAD_FD`, and an uninitialized local `x`.

## Control flow
Runs four `posix_fadvise` calls with `x` used as fd, offset, length, and advice, then verifies that a normal bad-fd call returns `EBADF`.

## Dependencies
Depends on MIPS64 libc and kernel handling of `posix_fadvise`.

## Integration points
Exercises Memcheck argument checking for the MIPS64 fadvise syscall ABI.

## Risks
Relies on Makefile warning suppression for intentional uninitialized use. Return-value checking is limited to the final non-undefined call.

## Test/build signals
Memcheck should report uninitialized uses in the first four calls; stderr should be quiet unless the final return value is not `EBADF`.
