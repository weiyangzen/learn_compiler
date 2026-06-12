# Research: sources/newlib-cygwin/newlib/libc/include/sys/errno.h

## Purpose
This header defines Newlib's `errno` access mechanism and numeric error namespace. It supports reentrant, thread-local, and Cygwin import/export models while publishing POSIX, BSD, SVr4, socket, and Newlib extension error constants.

## Important APIs/Data Structures
The key API is `errno`, which expands to `_tls_errno` under `_REENT_THREAD_LOCAL` or to `*__errno()` otherwise. It declares `int *__errno(void)`, optional system error lists, program invocation names for Cygwin/GNU visibility, `__errno_r(ptr)`, and constants from `EPERM` through `__ELASTERROR`.

## Control Flow
Compile-time branches select thread-local versus function-based `errno`, Cygwin visibility extras, and deprecated Cygwin constants with warning pragmas. Runtime control is delegated to the selected `errno` storage accessor.

## Dependencies
It includes `sys/reent.h` for `_REENT_ERRNO`, thread-local declarations, and import/export macros derived from configuration.

## Integration Points
Every libc and syscall wrapper that reports failure integrates through these constants and the `errno` macro. Reentrant functions use `__errno_r(ptr)` to access a supplied `_reent` context.

## Risks
Changing numeric values breaks ABI and application compatibility. The `errno` macro must match the configured reentrancy model. Deprecated constants using pragmas can affect warning output on Cygwin.

## Test/Build Signals
Tests should verify `errno` isolation across threads or `_reent` contexts, expected numeric constants, and compatibility aliases such as `EWOULDBLOCK == EAGAIN`. Cygwin/GNU visibility builds should verify imported names and warnings.
