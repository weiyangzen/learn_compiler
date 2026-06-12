# Research: sources/uclibc-ng/libm/arm/fclrexcpt.c

## Purpose
Implements ARM/VFP `feclearexcept`, clearing selected exception flags in the current floating-point environment.

## Important APIs/Data Structures
Primary API is `feclearexcept(int excepts)`. State lives in the ARM FPSCR accessed as `fpu_control_t`; `ARM_HAVE_VFP` gates register access.

## Control Flow
If VFP is unavailable, the function returns failure for nonzero `excepts` and success for a no-op. Otherwise it reads FPSCR, masks `excepts` with `FE_ALL_EXCEPT`, clears those bits, writes FPSCR only when changed, and returns 0.

## Dependencies
Depends on `<fenv.h>`, `<fpu_control.h>`, and `arm-features.h` for fenv masks, FPSCR access, and VFP availability.

## Integration Points
Built by `libm/arm/Makefile.arch` when fenv is enabled. It supplies ARM's public clear-exception operation for libm.

## Risks
Runtime behavior depends on `ARM_HAVE_VFP` accurately reflecting hardware availability. Clearing must not disturb unrelated FPSCR mode or condition bits.

## Test/Build Signals
Build signals include compiling for ARM with the expected VFP feature macros. Runtime tests should validate no-op success without VFP, nonzero failure without VFP, and correct flag clearing with VFP present.
