# Research: sources/newlib-cygwin/newlib/libm/machine/arm/fedisableexcept.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/arm/fedisableexcept.c` implements the ARM `fedisableexcept` fenv API. It disables exception traps and returns the previous enabled mask for hard-float builds and returns a success-oriented stub result for soft-float builds.

## Important APIs/Data Structures

- Public entry point: `fedisableexcept`.
- Shared register helpers from `_fenv.h`: `vmrs_fpscr` and `vmsr_fpscr`.
- Data types: `fenv_t`, `fexcept_t`, and `FE_*` masks from `<fenv.h>`.
- Key mask constants: `_ROUND_MASK` and `_FPU_MASK_SHIFT` where relevant.

## Control Flow

On hard-float ARM, the function reads FPSCR, extracts enabled exception bits at `_FPU_MASK_SHIFT`, clears requested bits, and writes the new FPSCR. Under `__SOFTFP__`, the register manipulation is compiled out, generally returning zero or a neutral value so the API remains linkable.

## Dependencies

The source depends on `_fenv.h`, ARM VFP FPSCR instructions, and the public fenv definitions supplied by Newlib headers.

## Integration Points

It participates in the ARM machine libm fenv implementation selected by `Makefile.inc`, supplying the public C99/POSIX fenv symbol for ARM targets.

## Risks

The main risks are incorrect bit mapping between FE masks and FPSCR fields, failure to preserve unrelated FPSCR bits, and soft-float behavior that reports success despite no hardware fenv state. Trap-enable functions are especially ABI-sensitive because ARM FPSCR stores enables shifted away from status flags.

## Test/Build Signals

Build signals include compilation in hard-float and soft-float multilibs. Runtime tests should exercise exception clearing/raising/testing, environment save/restore, rounding transitions, and enabled-exception masks on real VFP-capable targets.
