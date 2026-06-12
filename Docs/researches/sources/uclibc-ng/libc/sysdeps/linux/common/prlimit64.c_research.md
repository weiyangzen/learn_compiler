# Research: sources/uclibc-ng/libc/sysdeps/linux/common/prlimit64.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/prlimit64.c` provides the uClibc Linux implementation for resource-limit queries and updates, centered on `prlimit64`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `prlimit64`.

Symbol aliases include `strong_alias_untyped(prlimit64,prlimit)`.

Data declarations cover structs `rlimit64`; enums `__rlimit_resource`.

Kernel syscall selectors referenced here include `__NR_prlimit64`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/resource.h`, `sysdep.h`.

It depends on Linux syscall availability/signatures for `__NR_prlimit64`.

## Integration Points

The object integrates into libc as the common Linux implementation for `prlimit64`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `prlimit64` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
