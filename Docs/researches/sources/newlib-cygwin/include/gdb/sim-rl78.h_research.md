# Research: sources/newlib-cygwin/include/gdb/sim-rl78.h

## Purpose
Defines RL78 simulator register numbers shared with GDB.

## Important APIs/Data Structures
`enum sim_rl78_regnum` enumerates four banks of `r0` through `r7`, processor status word, `ES`, `CS`, PC, stack pointer low/high bytes, `PMC`, a memory pseudo-register, and `sim_rl78_num_regs`.

## Control Flow
The header has no runtime flow. Register IDs are used by GDB and the simulator for fetch/store operations and register-cache layout.

## Dependencies
No includes are required.

## Integration Points
Used by RL78 simulator implementation, GDB target support, banked register handling, stack/program counter display, and memory pseudo-register support.

## Risks
Register banking makes logical vs physical register interpretation important. SP is split into low/high register IDs, so consumers must combine or split values consistently.

## Test/Build Signals
Signals include RL78 simulator builds, banked-register tests, PC/PSW/CS/ES fetch tests, split-stack-pointer tests, and memory pseudo-register behavior checks.
