# Research: sources/valgrind/memcheck/tests/linux/sys-preadv_pwritev.c

## Purpose
Checks Memcheck validation of `preadv` and `pwritev` syscall arguments.

## Important APIs/data structures
Uses `struct iovec`, `pwritev`, `preadv`, file operations, `strlen`, and uninitialized heap-derived integers.

## Control flow
The program creates a file, performs valid vector write/read operations, then calls both syscalls with null, invalid, and underinitialized iovec pointers, invalid counts, negative offsets, bad file descriptors, and an invalid nested `iov_base`.

## Dependencies
Requires POSIX/GNU vectored pread/pwrite APIs exposed by libc.

## Integration points
Integrates with Memcheck's vectored I/O syscall wrappers, including validation of the array and pointed-to buffers.

## Risks
The uninitialized count comes from allocated but unwritten memory; compiler warnings are expected to be suppressed elsewhere in the test harness.

## Test/build signals
Valid calls should succeed before the bad cases. Under Memcheck, the deliberate bad cases should produce argument and address diagnostics.
