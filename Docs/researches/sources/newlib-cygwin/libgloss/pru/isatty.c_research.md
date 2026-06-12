# Research: sources/newlib-cygwin/libgloss/pru/isatty.c

## Purpose
Minimal PRU `_isatty` implementation for libc terminal queries.

## Important APIs/Data Structures
Exports `_isatty(int fd)` and treats descriptors as terminal-capable in the simple runtime model.

## Control Flow
Returns a fixed result without host probing.

## Dependencies
Depends only on newlib syscall naming.

## Integration Points
Included in PRU `libgloss.a` so stdio can decide buffering behavior.

## Risks
A fixed terminal answer may be wrong for redirected or non-console descriptors.

## Test/Build Signals
Link success and expected stdio buffering on PRU simulator/device tests are relevant signals.
