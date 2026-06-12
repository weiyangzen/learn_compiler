# Research: sources/uclibc-ng/libc/termios/tcflush.c

## Purpose

Implements `tcflush`, discarding queued terminal input/output.

## Important APIs/Data Structures

Calls `ioctl(fd, TCFLSH, queue_selector)` using POSIX selectors such as `TCIFLUSH`, `TCOFLUSH`, and `TCIOFLUSH`.

## Control Flow

The wrapper forwards the queue selector directly to the kernel and returns the ioctl result.

## Dependencies

Depends on `<errno.h>`, `<termios.h>`, and `<sys/ioctl.h>`.

## Integration Points

Integrated with terminal cleanup paths and interactive program input handling.

## Risks

Behavior is device-dependent and invalid selectors are kernel-validated.

## Test/Build Signals

Signals are pty tests that enqueue data, flush selected queues, and observe expected data loss.
