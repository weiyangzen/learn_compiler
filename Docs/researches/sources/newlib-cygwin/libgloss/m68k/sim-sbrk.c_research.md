# Research: sources/newlib-cygwin/libgloss/m68k/sim-sbrk.c

## Purpose
Implements `sbrk` for M68K simulator programs using the simulator `brk` syscall.

## Important APIs/Data Structures
`sbrk(int incr)`, static `curbrk`, external `_end[]`, external `brk(void *)`.

## Control Flow
Tracks the current break locally, advances it by `incr`, asks the simulator to set the new break, and returns the previous break on success.

## Dependencies
Depends on linker `_end` and `brk` from `simulator.S`.

## Integration Points
Feeds newlib allocation paths in simulator-linked M68K programs.

## Risks
The code advances `curbrk` before checking `brk`; on failure it returns `-1` but does not roll back the static pointer.

## Test/Build Signals
Build signal is `sbrk` resolving for malloc; runtime signal is heap growth mediated by simulated `brk`.
