# Research: sources/newlib-cygwin/newlib/libc/machine/cris/sys/errno.h

## Purpose
Defines CRIS/Linux-compatible `errno` values and reentrant errno access for CRIS newlib.

## Important APIs/Data Structures
Important APIs are `errno` as `(*__errno())`, `__errno_r(ptr)`, `_sys_errlist`, `_sys_nerr`, and a full set of Linux/CRIS numeric `E*` macros through `__ELASTERROR`.

## Control Flow
Header control flow is limited to include guards, C++ guards, and `_REENT_ONLY` handling. It maps errno values to kernel-compatible numbers.

## Dependencies
Depends on `<sys/reent.h>` for `_REENT_ERRNO` and on CRIS Linux syscall ABI values.

## Integration Points
Used by CRIS libc and applications so syscall wrappers and portable code agree on error numbers.

## Risks
Risk is numeric drift from the CRIS Linux kernel or generic newlib errno names, especially aliases such as `EWOULDBLOCK`, `EDEADLOCK`, `EFTYPE`, and `ENOTSUP`.

## Test/Build Signals
Header compile tests plus syscall tests that produce known errors should confirm errno values.
