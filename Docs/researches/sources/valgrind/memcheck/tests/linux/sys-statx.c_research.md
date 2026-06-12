# Research: sources/valgrind/memcheck/tests/linux/sys-statx.c

## Purpose
Compares ordinary `stat` with Linux `statx` or a second `stat` fallback to ensure Valgrind and libc expose consistent file metadata for `/tmp`.

## Important APIs/data structures
Uses `struct stat`, optionally `struct statx`, `syscall(__NR_statx)`, `STATX_ALL`, `assert`, and field comparison macros.

## Control flow
Initializes a `struct stat`, calls `stat("/tmp")`, then either calls `statx` or repeats `stat` depending on build-time availability. If comparison is enabled, it checks link count, uid, gid, mode, and inode.

## Dependencies
Depends on `config.h` macros, libc/kernel `statx` availability, and special handling for musl where syscall numbers may exist without matching structures.

## Integration points
Exercises Valgrind syscall wrapping for stat-family metadata writes and platform-specific structure layouts.

## Risks
`statx` may be declared but return `ENOSYS` on older kernels. Cross-filesystem or namespace behavior for `/tmp` must still make both calls observe the same object.

## Test/build signals
Assertions are the primary signal; failures indicate incompatible metadata or wrapper behavior.
