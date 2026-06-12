# Research: sources/newlib-cygwin/include/gdb/sim-arm.h

## Purpose
Defines the register numbering contract between the ARM simulator and GDB for `sim_fetch_register` and `sim_store_register`.

## Important APIs/Data Structures
`enum sim_arm_regs` enumerates ARM core registers `R0` through `R15` with `R15` as PC, floating-point registers `FP0` through `FP7`, `FPS`, `PS`, Maverick coprocessor registers, Maverick `DSPSC`, and Intel Wireless MMX coprocessor register ranges.

## Control Flow
There is no local runtime flow. GDB and simulator code use enum values as register IDs when exchanging raw register values through the remote-sim interface.

## Dependencies
Uses only C/C++ linkage guards and does not include `remote-sim.h` directly.

## Integration Points
Consumed by ARM simulator implementation, GDB ARM target code, register cache mapping, and tests that verify simulator register access.

## Risks
Register numbers must align exactly between GDB and the simulator. Optional coprocessor registers may not exist on all ARM variants, so callers must handle zero-length or unsupported register responses.

## Test/Build Signals
Signals include ARM simulator builds, fetch/store tests for core PC/status registers, optional coprocessor register tests, and GDB register display consistency checks.
