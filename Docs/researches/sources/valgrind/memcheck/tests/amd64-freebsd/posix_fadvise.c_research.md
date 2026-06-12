# Research: sources/valgrind/memcheck/tests/amd64-freebsd/posix_fadvise.c

## Purpose
FreeBSD amd64 test for Memcheck checking scalar definedness of `posix_fadvise` arguments and normal bad-file-descriptor return behavior.

## Important APIs/Data Structures
Uses `open`, `posix_fadvise`, `errno` value `EBADF`, and deliberately uninitialized local `int x` as syscall argument material.

## Control Flow
Creates `foo`, calls valid `posix_fadvise` variants, calls the API on a bad fd, then calls it repeatedly with `x` in each scalar position. Finally stores the return for a bad fd call and verifies it is `EBADF`.

## Dependencies
Depends on FreeBSD libc `posix_fadvise`, file creation flags, and Memcheck syscall pre-wrapper argument checking.

## Integration Points
Built by `amd64-freebsd/Makefile.am` and compared with `posix_fadvise.stderr.exp` through local stderr filtering.

## Risks
The uninitialized `x` is intentional; compiler warnings must remain suppressed. Return conventions for `posix_fadvise` differ from errno-setting syscalls, so the test checks the return value directly.

## Test/Build Signals
Passing signal is expected Memcheck undefined-argument diagnostics and no `Unexpected return value` message.
