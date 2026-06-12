# Research: sources/uclibc-ng/libc/sysdeps/linux/common/setrlimit64.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/setrlimit64.c` provides the uClibc Linux implementation for process credential/session/resource setters, centered on `setrlimit64`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `setrlimit64`.

Symbol aliases include `strong_alias_untyped(setrlimit64,setrlimit)`.

Data declarations cover structs `rlimit64`, `rlimit`.

Kernel syscall selectors referenced here include `__NR_prlimit64`, `__NR_usetrlimit`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `_lfs_64.h`, `bits/wordsize.h`, `sys/resource.h`, `sys/syscall.h`, `stddef.h`.

It depends on Linux syscall availability/signatures for `__NR_prlimit64`, `__NR_usetrlimit`.

## Integration Points

The object integrates into libc as the common Linux implementation for `setrlimit64`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `setrlimit64` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
