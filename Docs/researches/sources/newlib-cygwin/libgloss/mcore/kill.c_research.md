# Research: sources/newlib-cygwin/libgloss/mcore/kill.c

## Purpose
Signal/kill stub for MCore.

## Important APIs/Data Structures
`_kill(int pid, int sig)`.

## Control Flow
If the pid equals `__MYPID`, calls `_exit(sig)`; otherwise returns success.

## Dependencies
`glue.h`, `<unistd.h>`, `_exit`.

## Integration Points
Used by `_raise` and libc signal paths.

## Risks
Signals are converted to termination and invalid pids are not rejected.

## Test/Build Signals
Runtime signal is breakpoint exit for self-kill.
