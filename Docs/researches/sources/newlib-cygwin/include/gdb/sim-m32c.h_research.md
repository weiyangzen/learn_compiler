# Research: sources/newlib-cygwin/include/gdb/sim-m32c.h

## Purpose
Defines M32C simulator register numbers for GDB. The enum captures banked general registers, stack/program state, and DMA-related registers.

## Important APIs/Data Structures
`enum m32c_sim_reg` includes bank 0 and bank 1 `r0`-`r3`, `a0/a1`, `fb`, `sb`, user and interrupt stack pointers, PC, interrupt base, flags, saved flag/pointer/vector registers, DMA mode/count/request/address/source registers, and `m32c_sim_reg_num_regs`.

## Control Flow
No local control flow exists. Register enum values are consumed by simulator register access and GDB register-cache mapping.

## Dependencies
None beyond C enum support.

## Integration Points
Used by the M32C simulator, GDB target code, and tests that verify bank switching, stack state, and DMA register visibility.

## Risks
Banked register names are easy to confuse. GDB and the simulator must agree on whether the enum addresses physical banks or current logical registers.

## Test/Build Signals
Signals include M32C simulator builds, banked-register fetch/store tests, PC/flag/stack-pointer tests, and DMA register mapping tests.
