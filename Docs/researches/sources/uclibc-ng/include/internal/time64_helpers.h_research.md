# Research: sources/uclibc-ng/include/internal/time64_helpers.h

## Purpose
`internal/time64_helpers.h` provides internal helper structures and conversion macros for 64-bit time syscalls on uClibc-ng. It helps convert `timespec` and `itimerspec` inputs into kernel-facing 64-bit layouts.

## Important APIs/data structures
`struct __ts64_struct` contains signed 64-bit `tv_sec` and `tv_nsec`. `struct __its64_struct` flattens interval and value seconds/nanoseconds into four signed 64-bit fields. `TO_TS64_P(ts)` and `TO_ITS64_P(its)` produce pointers to compound-literal converted structures or `NULL` when the input pointer is null.

## Control flow
At preprocessing time, the header rejects 64-bit time on 32-bit targets when the Linux version is older than 5.1. At expression time, the conversion macros check for null, cast the input to the standard structure type, copy fields into a compound literal, and return its address.

## Dependencies
It includes `<linux/version.h>`, `<bits/types.h>`, `<time.h>`, `and <stddef.h>. It depends on __UCLIBC_USE_TIME64__`, `__TARGET_ARCH_BITS__`, `LINUX_VERSION_CODE`, `KERNEL_VERSION`, `and __S64_TYPE`.

## Integration points
Internal syscall wrappers for time APIs can use these helpers when calling time64 kernel interfaces. The macros integrate with `features.h` time64 decisions and Linux kernel version constraints.

## Risks
The compound-literal pointer is only valid for the lifetime of the full expression, so callers must pass it directly and not store it. The macro casts inputs multiple times, so side-effecting arguments are unsafe. The kernel version guard is a hard build stop.

## Test/build signals
Compile tests should cover 32-bit and 64-bit targets, time64 enabled and disabled, and Linux version boundaries around 5.1. Wrapper tests should verify null preservation and correct field conversion for `timespec` and `itimerspec`.
