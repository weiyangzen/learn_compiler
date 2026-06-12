# Research: sources/newlib-cygwin/include/gdb/sim-frv.h

## Purpose
Defines FR-V simulator register numbering used by GDB. It provides compact constants for large general, floating, and special-purpose register spaces.

## Important APIs/Data Structures
`enum sim_frv_regs` marks `GR0` through `GR63`, `FR0` through `FR63`, PC, and a contiguous special-purpose register range `SIM_FRV_SPR0_REGNUM` through `SIM_FRV_SPR4095_REGNUM`. Comments specify that opcode `H_SPR_*` offsets are added to `SIM_FRV_SPR0_REGNUM`.

## Control Flow
No control flow is present. GDB computes register IDs and calls simulator register fetch/store operations.

## Dependencies
No headers are included, but meaningful SPR offsets come from `opcodes/frv-desc.h`.

## Integration Points
Used by the FR-V simulator, GDB FR-V target code, and register cache/display code.

## Risks
The SPR space is large and offset-based. Using raw SPR IDs instead of adding to `SIM_FRV_SPR0_REGNUM` will access the wrong register.

## Test/Build Signals
Signals include FR-V simulator builds, register fetch/store tests for GR/FR/PC, and SPR tests using known `H_SPR_*` offsets such as the link register.
