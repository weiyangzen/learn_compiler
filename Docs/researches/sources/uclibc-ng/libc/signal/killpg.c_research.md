# Research: sources/uclibc-ng/libc/signal/killpg.c

## Purpose

`killpg.c` implements `killpg`, sending a signal to every process in a process group by delegating to `kill` with a negative process-group id.

## Important APIs and Data Structures

The public API is `killpg(__pid_t pgrp, int sig)`. It uses `errno`/`EINVAL` for invalid negative group ids and the `kill` system interface for delivery.

## Control Flow

The function checks `pgrp < 0`, sets `EINVAL` and returns `-1` on invalid input, otherwise calls `kill(-pgrp, sig)`. A zero group id naturally maps to `kill(0, sig)` for the current process group.

## Dependencies

Dependencies include `<signal.h>`, `<errno.h>`, `__set_errno`, `and the libc kill` wrapper.

## Integration Points

It integrates the BSD/POSIX process-group API with the existing signal delivery path.

## Risks

Risks are small but include preserving the exact `pgrp == 0` semantics and not accepting negative process groups, since `kill` itself gives negative values special meaning.

## Test and Build Signals

Build signals are normal signal subsystem builds. Test signals should cover negative `pgrp`, zero `pgrp`, signal number validation delegated to `kill`, and permission/error propagation.
