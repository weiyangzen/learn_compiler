# Research: sources/uclibc-ng/libc/termios/tcdrain.c

## Purpose

Implements cancellable `tcdrain`, waiting for queued terminal output to drain.

## Important APIs/Data Structures

Defines `__libc_tcdrain`/`tcdrain` and calls `ioctl(fd, TCSBRK, 1)` through cancellation-aware syscall wrappers when enabled.

## Control Flow

The wrapper enters a cancellation point, issues the ioctl, exits the cancellation point, and returns the ioctl result.

## Dependencies

Depends on `<errno.h>`, `<termios.h>`, `<sys/ioctl.h>`, and `<sysdep-cancel.h>`.

## Integration Points

Integrated with POSIX thread cancellation and terminal output control.

## Risks

Cancellation boundaries must be correct; otherwise blocked terminal drains may ignore thread cancellation.

## Test/Build Signals

Signals are build coverage with and without cancellation plus pty/serial tests for `tcdrain`.
