# Research: sources/uclibc-ng/libc/termios/kernel_termios.h

## Purpose

Defines the kernel-facing termios structure and ioctl constants used to translate between libc and Linux termios layouts.

## Important APIs/Data Structures

Defines `struct __kernel_termios`, `__KERNEL_NCCS`, optional `_HAVE_C_ISPEED`/`_HAVE_C_OSPEED`, and fallback `TCGETS`/`TCSETS` command values for several architectures.

## Control Flow

No runtime flow exists; `tcgetattr.c` and `tcsetattr.c` include it to copy fields to/from kernel layout.

## Dependencies

Depends on `<termios.h>` and architecture macros that determine kernel control character count and speed fields.

## Integration Points

Integrated with termios ioctl wrappers and all terminal attribute get/set operations.

## Risks

A wrong `__KERNEL_NCCS` or ioctl value corrupts control-character translation or sends the wrong command to the kernel.

## Test/Build Signals

Signals are builds on architecture variants and pty tests for getting/setting control characters and speeds.
