# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_msa.S

## Purpose
MSA vector context save and restore routines, optionally including FPU control state when CP1 is active.

## Important APIs/data structures
Exports `_msactx_save` and `_msactx_load` when supported by ISA/microMIPS conditions. Uses context IDs `LINKCTX_TYPE_MSA` and `LINKCTX_TYPE_FMSA`, `MSACTX_MSACSR`, optional `MSACTX_FCSR`, and 32 MSA vector register slots.

## Control flow
Save exits if Config5 MSAEN is clear. If CP1 is enabled, it saves FCSR and marks combined FPU+MSA context; it always saves MSACSR and vector registers. Load validates the context type, enables CP1 for combined state, enables MSA in Config5, restores MSACSR and vector registers.

## Dependencies
Depends on MSA assembler mode, FP64 mode, CP0 Config5/Status bits, and HAL context layout macros.

## Integration points
Used by exception/context chains for code using MSA vector registers.

## Risks
Load mutates Config5 and Status. The final restore uses `ld.w` for `$w31` while other registers use `ld.d`, which is notable and should be verified against intended context layout.

## Test/build signals
Assemble only on supported ISA modes. Runtime tests should save/restore all MSA registers, MSACSR, and FCSR with CP1 enabled and disabled.
