# Research: sources/newlib-cygwin/include/gdb/sim-lm32.h

## Purpose
Defines LatticeMico32 simulator register numbering for GDB remote-sim integration.

## Important APIs/Data Structures
`enum sim_lm32_regs` enumerates general registers `R0` through `R25`, named ABI/control registers `GP`, `FP`, `SP`, `RA`, `BA`, `EA`, `PC`, exception/interrupt registers `EID`, `EBA`, `DEBA`, `IE`, `IM`, `IP`, and `SIM_LM32_NUM_REGS`.

## Control Flow
No executable flow exists. GDB and simulator code use the enum to exchange raw register values through fetch/store calls.

## Dependencies
Only C/C++ linkage guards.

## Integration Points
Used by LM32 simulator implementation, GDB LM32 target support, register-cache layout, and ABI-aware stack/frame handling.

## Risks
The enum order is the register ABI between components. Any mismatch changes PC/SP/interrupt-state interpretation and can break stepping or exception handling.

## Test/Build Signals
Signals include LM32 simulator builds, fetch/store roundtrips for PC/SP/RA and interrupt registers, and run/step tests validating stop-state register values.
