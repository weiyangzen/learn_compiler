# Research: sources/newlib-cygwin/libgloss/mips/include/mips/ctx.S

## Purpose
Assembly macros for saving and restoring the general-purpose MIPS exception context in the HAL `gpctx` layout.

## Important APIs/data structures
Defines `_gpctx_save` and `_gpctx_load` macros. Uses `CTX_REG`, `CTX_LINK`, `CTX_HI0`, `CTX_LO0`, `CTX_EPC`, and `CTX_STATUS` offsets from `<mips/hal.h>`.

## Control flow
Save stores general registers, clears the linked-context pointer, optionally saves HI/LO for pre-R6 ISA, saves EPC and Status, and leaves Status in `va0`. Load optionally restores HI/LO, restores most registers, disables interrupts, restores Status and EPC, restores kernel/stack/final registers, and restores `$4` last because it holds the context pointer.

## Dependencies
Depends on `<mips/regdef.h>`, `<mips/asm.h>`, `<mips/cpu.h>`, and `<mips/hal.h>`.

## Integration points
Included by `mips_excpt_entry.S` and boot exception chaining code.

## Risks
Context layout must exactly match the C `struct gpctx`. `$27/k1` must be saved before invoking `_gpctx_save`, as the macro documents.

## Test/build signals
Exception round-trip tests should compare all saved/restored registers, EPC, Status, and HI/LO on pre-R6 targets.
