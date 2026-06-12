# Research: sources/newlib-cygwin/libgloss/or1k/mmu-asm.S

## Purpose
Implements OR1K instruction and data MMU enable/disable helpers.

## Important APIs/Data Structures
Exports `or1k_dmmu_enable`, `or1k_dmmu_disable`, `or1k_immu_enable`, and `or1k_immu_disable`. Uses SR DME/IME masks plus EPCR/ESR SPRs.

## Control Flow
Each helper builds a new SR value with the requested MMU bit set or cleared, writes it to ESR, writes the caller return address to EPCR, and returns via `l.rfe` so the state change takes effect through exception-return semantics.

## Dependencies
Depends on `or1k-asm.h`, `or1k-sprs.h`, and the OR1K requirement that MMU state changes use `l.rfe`.

## Integration Points
Exposed through `or1k-support.h` for runtime/application MMU control.

## Risks
The code does not check whether MMUs are present before toggling bits. Incorrect return address handling would resume at the wrong address.

## Test/Build Signals
Tests need simulator/hardware support for IMMU/DMMU presence and should verify both enable and disable return to the caller with expected SR bits.
