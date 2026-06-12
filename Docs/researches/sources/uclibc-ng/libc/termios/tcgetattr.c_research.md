# Research: sources/uclibc-ng/libc/termios/tcgetattr.c

## Purpose

Implements `tcgetattr`, translating Linux kernel termios data into libc `struct termios`.

## Important APIs/Data Structures

Uses `struct __kernel_termios`, `TCGETS`, `mempcpy`/`memcpy`/`memset`, optional `c_ispeed`/`c_ospeed`, and fills extra libc control characters with `_POSIX_VDISABLE`.

## Control Flow

The function issues `ioctl(fd, TCGETS, &k_termios)`, copies flag/line/speed fields on success, copies kernel control chars, fills remaining `NCCS - __KERNEL_NCCS` slots, and returns the ioctl result.

## Dependencies

Depends on `<features.h>`, `<string.h>`, `<termios.h>`, `<unistd.h>`, `<sys/ioctl.h>`, `<sys/types.h>`, and `kernel_termios.h`.

## Integration Points

Integrated with `isatty`, terminal attribute inspection, and higher-level tty helpers.

## Risks

The translation must match both kernel and libc control-character counts; mistakes can leave uninitialized control chars or lose speed fields.

## Test/Build Signals

Signals are pty tests for retrieving flags, speeds, and control chars across architectures with different `__KERNEL_NCCS`.
