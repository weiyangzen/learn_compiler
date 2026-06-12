# Research: sources/newlib-cygwin/libgloss/rx/sigprocmask.S

## Purpose
This file provides an RX `sigprocmask` syscall veneer using a locally assigned syscall number.

## Important APIs/Data Structures
It defines `SYS_sigprocmask 127` and exports `__sigprocmask` plus weak `_sigprocmask` through `S(sigprocmask)`.

## Control Flow
The generated wrapper loads 127 into `r5`, executes `int #255`, and returns to the caller with the monitor result.

## Dependencies
It includes `rxsys.h` for wrapper generation and depends on the monitor treating syscall 127 as `sigprocmask`.

## Integration Points
It gives newlib or application signal-mask code a linkable symbol even on a bare-metal RX target.

## Risks
The syscall number overlaps with `sleep.S` in this subset, so behavior depends entirely on the monitor ABI or may be a placeholder. Bare-metal environments may not implement signals at all.

## Test/Build Signals
Build signals are assembly success. Runtime validation should verify `sigprocmask` behavior under the exact simulator/monitor rather than assuming POSIX semantics.
