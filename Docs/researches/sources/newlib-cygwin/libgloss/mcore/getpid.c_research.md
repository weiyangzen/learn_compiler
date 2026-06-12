# Research: sources/newlib-cygwin/libgloss/mcore/getpid.c

## Purpose
Single-process pid stub.

## Important APIs/Data Structures
`_getpid(void)`, `__MYPID`.

## Control Flow
Returns the fixed libgloss process id.

## Dependencies
`glue.h`.

## Integration Points
Feeds `_raise` and libc process APIs in the bare-metal environment.

## Risks
No process isolation or host pid mapping exists.

## Test/Build Signals
Runtime signal is a stable fake pid.
