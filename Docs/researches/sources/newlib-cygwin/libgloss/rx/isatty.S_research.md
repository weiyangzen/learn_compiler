# Research: sources/newlib-cygwin/libgloss/rx/isatty.S

## Purpose
This file provides a minimal RX `isatty` implementation that treats every descriptor as a terminal.

## Important APIs/Data Structures
It exports `__isatty` and weak `_isatty`. There are no data structures or syscall numbers; the function simply returns integer `1` in `r1`.

## Control Flow
On entry it ignores the file descriptor argument, moves `1` to the return register, and returns with `rts`.

## Dependencies
It depends only on RX assembler syntax and the RX ABI return register. It does not include `rxsys.h` or call the monitor.

## Integration Points
Newlib stdio uses `isatty` to decide terminal behavior. This stub makes RX bare-metal descriptors look interactive even when backed by simulator files.

## Risks
Always returning true can produce terminal-oriented buffering or behavior for non-terminal files. It also hides bad file descriptors instead of reporting failure.

## Test/Build Signals
Build signals are basic assembly success. Runtime tests should confirm stdio buffering expectations for the intended RX execution environment.
