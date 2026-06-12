# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/brk.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/brk.c` provides the uClibc Linux implementation for brk libc interface, centered on `brk`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `brk`.

Public prototypes include `__init_brk`.

Kernel syscall selectors referenced here include `__NR_brk`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

## Dependencies

Includes used by this file are `unistd.h`, `sys/syscall.h`, `errno.h`, `sysdep.h`.

It depends on Linux syscall availability/signatures for `__NR_brk`.

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

The object integrates into libc as the CRIS implementation for `brk`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `brk` success and errno failure paths.
