# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/__syscall_error.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/csky/__syscall_error.c` provides the uClibc Linux implementation for --syscall-error libc interface, centered on `__syscall_error`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `__syscall_error`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

## Dependencies

Includes used by this file are `errno.h`, `features.h`.

As a CSKY sysdeps file, it depends on the CSKY register ABI, compiler predefined macros, and adjacent CSKY bits headers.

## Integration Points

The object integrates into libc as the CSKY implementation for `__syscall_error`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CSKY uClibc port and verify compiler/assembler acceptance of the port-specific headers or assembly.

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `__syscall_error` success and errno failure paths.
