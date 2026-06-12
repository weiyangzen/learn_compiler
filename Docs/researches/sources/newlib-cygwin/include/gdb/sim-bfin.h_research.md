# Research: sources/newlib-cygwin/include/gdb/sim-bfin.h

## Purpose
Defines Blackfin simulator register numbers shared with GDB. It is the register-ID ABI for remote-sim register access.

## Important APIs/Data Structures
`enum sim_bfin_regnum` starts at `SIM_BFIN_R0_REGNUM = 0` and covers data registers, pointer registers, stack/frame pointers, index/modify/base/length registers, accumulator halves, status and return registers, loop counters/bounds, cycle counters, user stack pointer, exception/interrupt return registers, PC, condition code, text/data address markers, and `IPEND`.

## Control Flow
No logic is present. Consumers pass these constants to simulator register accessors and map them to GDB register-cache slots.

## Dependencies
None beyond C enum support.

## Integration Points
Used by Blackfin simulator, GDB Blackfin target integration, register dump/display code, and testsuite support for simulator execution.

## Risks
The enum includes non-architectural address markers alongside registers; consumers must know which values are fetchable registers. Numeric drift between simulator and GDB breaks register state display and modification.

## Test/Build Signals
Signals include Blackfin simulator builds, register fetch/store roundtrips for PC/SP/status/loop registers, and execution tests validating stop-state register values.
