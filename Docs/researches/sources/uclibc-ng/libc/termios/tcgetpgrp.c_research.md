# Research: sources/uclibc-ng/libc/termios/tcgetpgrp.c

## Purpose

Implements `tcgetpgrp`, returning the foreground process group for a terminal.

## Important APIs/Data Structures

Uses `pid_t pgrp` and `ioctl(fd, TIOCGPGRP, &pgrp)`. Public symbol is hidden for libc internals.

## Control Flow

The function initializes a process-group variable via ioctl and returns it on success; on ioctl failure it returns `-1` with errno from the kernel.

## Dependencies

Depends on `<sys/ioctl.h>`, `<errno.h>`, `<unistd.h>`, and `<sys/types.h>`.

## Integration Points

Integrated with job-control APIs and shell/terminal process group management.

## Risks

Requires a controlling terminal; behavior on non-tty fds depends on kernel errno.

## Test/Build Signals

Signals are pty job-control tests and non-tty failure tests.
