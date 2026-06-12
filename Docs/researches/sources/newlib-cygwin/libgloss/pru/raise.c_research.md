# Research: sources/newlib-cygwin/libgloss/pru/raise.c

## Purpose
Implements PRU `_raise` by routing a signal to the current process id through `_kill`.

## Important APIs/Data Structures
Exports `_raise(int sig)` and imports `_kill(int, int)` plus `_getpid()`.

## Control Flow
Fetches the current process id, calls `_kill(pid, sig)`, and returns that result.

## Dependencies
Depends on PRU implementations or stubs for `_getpid` and `_kill`.

## Integration Points
Satisfies libc signal/raise references in PRU-linked programs.

## Risks
On process-less targets `_kill` is usually a stub, so `_raise` reports failure rather than delivering a real signal.

## Test/Build Signals
Link success and a test confirming `_raise` follows `_kill(_getpid(), sig)` are the signals.
