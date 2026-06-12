# Research: sources/newlib-cygwin/newlib/libc/reent/stat64r.c

## Purpose
Provides the reentrant wrapper `_stat64_r` for large-file path stat.

## Important APIs/Data Structures
`_stat64_r(struct _reent *ptr, ...)`, underlying `_stat64` syscall, global `errno`, and `_REENT_ERRNO(ptr)`.

## Control Flow
The wrapper clears global `errno`, calls `_stat64` with the user arguments, and when the syscall returns `-1` with nonzero `errno`, copies that value into the supplied reentrancy structure before returning the syscall result.

## Dependencies
`reent.h`, `_syslist.h`, the relevant public syscall header, and the target-provided low-level syscall symbol. This source is additionally gated by large-file support.

## Integration Points
Used by libc internals and applications that call reentrant newlib syscall forms so errno is stored in caller-provided reent state rather than only global storage.

## Risks
Correct errno propagation depends on the target syscall setting global `errno`. The implementation is suppressed when `_REENT_ONLY` implies `REENTRANT_SYSCALLS_PROVIDED` or when the target provides its own wrapper.

## Test/Build Signals
Build signals include inclusion from `reent/Makefile.inc`, target `REENTRANT_SYSCALLS_PROVIDED`, and any feature gate such as large-file support. Tests should stub the underlying syscall for success, failure with errno, and failure without errno.
