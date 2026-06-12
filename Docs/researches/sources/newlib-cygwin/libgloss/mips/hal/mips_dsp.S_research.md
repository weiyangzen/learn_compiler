# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_dsp.S

## Purpose
Save and restore MIPS DSP ASE context for exception or context-management code.

## Important APIs/data structures
Exports `_dsp_save` and `_dsp_load`. Uses linked-context headers from `<mips/hal.h>`, including `LINKCTX_TYPE_DSP`, `DSPCTX_DSPC`, and accumulator save slots for AC1 through AC3.

## Control flow
Save clears the next pointer, checks Config3 DSP presence and Status MX enablement, reads DSP control and accumulator hi/lo registers, stores them, and returns the context type. Load checks the context ID and DSP support, enables Status MX with interrupts disabled, and restores DSP control and accumulators.

## Dependencies
Depends on DSP assembler mode, CP0 Config3/Status bits, and MIPS HAL context layout macros.

## Integration points
Used by exception/context save chains for programs using the DSP ASE.

## Risks
Only saves DSP-specific state beyond the base HI/LO context; callers must combine it with general context saving. Loading forcibly enables DSP and changes Status.

## Test/build signals
Assemble with DSP ASE support. Runtime tests should verify save/load round trips with DSP enabled, disabled, and unsupported.
