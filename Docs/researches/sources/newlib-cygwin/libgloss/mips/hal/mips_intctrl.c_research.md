# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_intctrl.c

## Purpose
Interrupt vector patching and weak default interrupt mask/acknowledge operations for MIPS HAL interrupt control.

## Important APIs/data structures
Exports `_mips_intpatch`, weak `_mips_intmask`, and weak `_mips_intack`. Uses EBASE, `__isr_vec_space`, patch offsets that vary by endianness and microMIPS, and CP0 Status/Cause bits.

## Control flow
`_mips_intpatch` computes a vector address from EBASE and index, optionally patches an instruction to save `k1` into `KScratch1`, patches handler address immediates for 32-bit or 64-bit pointers, then syncs I-cache. `_mips_intmask` disables interrupts, updates Status interrupt mask bits, restores interrupt state, and returns previous enablement. `_mips_intack` clears software interrupt pending bits.

## Dependencies
Depends on `<mips/intctrl.h>`, CP0 helpers, and `m32_sync_icache`.

## Integration points
Used after exception vector generation to install interrupt handlers dynamically.

## Risks
Patch offsets must match ISR fragment instruction encoding. `_mips_intack` contains a condition `if ((index < 0) && (index > 1))` that can never be true, likely intended as an out-of-range check.

## Test/build signals
Disassemble patched vectors, test handler install on endian and microMIPS variants, and verify mask/ack behavior for software and hardware interrupt indices.
