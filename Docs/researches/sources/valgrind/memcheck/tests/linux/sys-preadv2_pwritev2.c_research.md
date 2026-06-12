# Research: sources/valgrind/memcheck/tests/linux/sys-preadv2_pwritev2.c

## Purpose
Checks Memcheck validation of Linux `preadv2` and `pwritev2`, covering valid vector I/O and bad iovec, count, offset, fd, and flag cases.

## Important APIs/data structures
Uses `struct iovec`, `pwritev2`, `preadv2`, `open`, `close`, `unlink`, `strlen`, `malloc`, and `../../memcheck.h`.

## Control flow
Creates a file, writes and reads using two valid iovec entries, then allocates uninitialized memory to produce invalid count and flag values. It exercises null, invalid, and undersized iovec pointers, negative and uninitialized counts, negative offsets, bad fds, undefined flags, and an invalid `iov_base`.

## Dependencies
Requires GNU declarations for `preadv2`/`pwritev2` and Linux syscall support.

## Integration points
Targets Valgrind wrappers for vectored I/O syscalls and their nested memory ranges.

## Risks
`preadv2`/`pwritev2` availability varies by kernel and libc. The valid path exits on syscall failure, so unsupported environments may not reach diagnostic cases.

## Test/build signals
Successful setup removes `prwv2_source` at the end. Memcheck should identify deliberate bad top-level and nested vector arguments.
