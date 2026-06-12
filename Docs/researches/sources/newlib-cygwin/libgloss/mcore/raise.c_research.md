# Research: sources/newlib-cygwin/libgloss/mcore/raise.c

## Purpose
Signal raise adapter.

## Important APIs/Data Structures
`_raise(int sig)`.

## Control Flow
Calls `_getpid()` and passes the pid plus signal to `_kill`.

## Dependencies
`glue.h`, `_kill`, `_getpid`.

## Integration Points
Connects libc `raise` semantics to the bare-metal kill/exit path.

## Risks
All signals share `_kill` behavior and may terminate the program.

## Test/Build Signals
Runtime signal is whatever `_kill(__MYPID,sig)` does.
