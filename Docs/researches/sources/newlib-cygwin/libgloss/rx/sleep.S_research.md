# Research: sources/newlib-cygwin/libgloss/rx/sleep.S

## Purpose
This file provides an RX `sleep` syscall veneer using a locally assigned syscall number.

## Important APIs/Data Structures
It defines `SYS_sleep 127` and exports `__sleep` plus weak `_sleep` through `S(sleep)`.

## Control Flow
The wrapper loads 127 into `r5`, executes `int #255`, and returns the monitor's result.

## Dependencies
It includes `rxsys.h` and depends on interrupt-255 monitor support for syscall number 127.

## Integration Points
It supplies a low-level sleep hook for code that expects a libc `sleep` backend on RX.

## Risks
The syscall number is also used by `sigprocmask.S`, making this highly monitor-specific and potentially ambiguous. There is no fallback delay loop.

## Test/Build Signals
Build signals are assembly success. Runtime tests should confirm the call blocks for the requested duration or reports unsupported behavior as expected by the target monitor.
