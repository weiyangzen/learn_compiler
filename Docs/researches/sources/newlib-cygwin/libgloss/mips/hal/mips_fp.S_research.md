# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_fp.S

## Purpose
Floating-point context save and restore routines for MIPS HAL exception/context chains.

## Important APIs/data structures
Exports `_fpctx_save` and `_fpctx_load`. Uses linked context IDs `LINKCTX_TYPE_FP32` and `LINKCTX_TYPE_FP64`, FP CSR storage, and FP register slots from `<mips/hal.h>`.

## Control flow
Save exits if CP1 is disabled, stores FCSR and even FP registers, then checks Status FR; if FR is set, it also stores odd FP registers and marks FP64. Load validates context ID, enables CP1 with interrupts disabled, restores odd registers for FP64, then restores FCSR and base FP registers.

## Dependencies
Depends on hardfloat/doublefloat assembler modes, CP0 Status bits, and MIPS FP load/store instructions.

## Integration points
Used by exception handlers or context managers that preserve floating-point state separately from general registers.

## Risks
Loading changes CP0 Status by enabling CP1. The code assumes doubleword FP stores are valid for the configured FP ABI and target.

## Test/build signals
Assemble under hard-float configurations. Runtime round-trip tests should cover FP32 and FP64 modes, CP1 disabled save, and FCSR preservation.
