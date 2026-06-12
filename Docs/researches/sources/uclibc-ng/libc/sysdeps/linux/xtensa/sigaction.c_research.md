# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/sigaction.c

## Purpose

Implements Xtensa `sigaction` translation from libc `struct sigaction` to the kernel ABI and installs the default restorer.

## Important APIs/Data Structures

Defines `__libc_sigaction`/`sigaction` aliases. It uses `struct kernel_sigaction`, `SA_RESTORER`, `__default_sa_restorer`, `__NR_rt_sigaction`, and signal-set size validation.

## Control Flow

The wrapper rejects invalid signal numbers, copies handler/mask/flags into kernel layout, adds `SA_RESTORER`, calls the rt sigaction syscall, and copies old action data back to user layout when requested.

## Dependencies

Depends on `<errno.h>`, `<signal.h>`, `<sys/syscall.h>`, `<string.h>`, `bits/kernel_sigaction.h`, and `sigrestorer.S`.

## Integration Points

Integrated with libc signal installation, `sigrestorer.S`, and all code that expects Xtensa signal frames to return via `rt_sigreturn`.

## Risks

Kernel/libc structure mismatches or missing restorer flags can make signal delivery or return fail catastrophically.

## Test/Build Signals

Signals are build/link of `__default_sa_restorer` and signal tests installing handlers, retrieving old handlers, and returning normally from a delivered signal.
