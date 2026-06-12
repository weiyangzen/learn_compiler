# Research: sources/newlib-cygwin/include/gdb/sim-rx.h

## Purpose
Defines Renesas RX simulator register numbering used by GDB.

## Important APIs/Data Structures
`enum sim_rx_regnum` covers general registers `r0` through `r15`, user and interrupt stack pointers, processor status, PC, interrupt table base, backup PSW/PC, fast interrupt vector, floating-point status word, accumulator, and `sim_rx_num_regs`.

## Control Flow
No executable control flow exists. Consumers use the enum as register IDs for simulator register access.

## Dependencies
No external headers are included.

## Integration Points
Used by RX simulator, GDB RX target support, exception/interrupt state display, and register-cache definitions.

## Risks
Exception-related registers (`BPSW`, `BPC`, `FINTV`) must match simulator state exactly for debugging interrupts. Accumulator and FPSW availability can be variant-sensitive.

## Test/Build Signals
Signals include RX simulator builds, register fetch/store tests for PC/SP/PSW, interrupt backup register tests, and accumulator/FPSW display tests.
