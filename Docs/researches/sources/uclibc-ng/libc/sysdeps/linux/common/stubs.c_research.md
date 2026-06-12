# Research: sources/uclibc-ng/libc/sysdeps/linux/common/stubs.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/stubs.c` collects intentionally weak or unsupported compatibility stubs so link-time ABI names exist even when the implementation is absent for this configuration.

## Important APIs and Data Structures

Functions defined here include `enosys_stub`, `ret_enosys_stub`.

Symbol aliases include `strong_alias(enosys_stub,stub)`, `strong_alias(ret_enosys_stub,stub)`.

Important macros/constants include `make_stub`, `make_ret_stub`.

Kernel syscall selectors referenced here include `__NR_fadvise64_64`, `__NR_arm_fadvise64_64`, `__NR_fadvise64`, `__NR_ioperm`, `__NR_iopl`, `__NR_accept`, `__NR_socketcall`, `__NR_accept4`, `__NR_arch_prctl`, `__NR_bdflush`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `errno.h`, `bits/wordsize.h`, `sys/syscall.h`.

It depends on Linux syscall availability/signatures for `__NR_fadvise64_64`, `__NR_arm_fadvise64_64`, `__NR_fadvise64`, `__NR_ioperm`, `__NR_iopl`, `__NR_accept`, `__NR_socketcall`, `__NR_accept4`, `__NR_arch_prctl`, `__NR_bdflush`.

## Integration Points

The object integrates into libc as the common Linux implementation for `enosys_stub`, `ret_enosys_stub`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `stubs` success and errno failure paths.
