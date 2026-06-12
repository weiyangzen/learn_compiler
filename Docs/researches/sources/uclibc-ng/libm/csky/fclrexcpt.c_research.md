# Research: sources/uclibc-ng/libm/csky/fclrexcpt.c

## Purpose

`feclearexcept` clears selected CSKY exception status and cause bits.

## Important APIs and Data Structures

`feclearexcept(int excepts)`, `FE_ALL_EXCEPT`, and `CAUSE_SHIFT` are key. The function updates FPSR rather than FPCR.

## Control Flow

It masks requested exceptions, reads FPSR, clears both low flag bits and shifted cause bits, writes FPSR back, and returns success.

## Dependencies

These CSKY files depend on `<fenv.h>`, `<fpu_control.h>`, and, where exception enable/cause layout is needed, `fenv_libc.h`. Register access goes through `_FPU_GETCW`, `_FPU_SETCW`, `_FPU_GETFPSR`, and `_FPU_SETFPSR`.

## Integration Points

The file participates in the CSKY architecture libm fenv implementation selected by `csky/Makefile.arch` when `UCLIBC_HAS_FENV=y`. It must match CSKY `fenv_t` fields `__fpcr` and `__fpsr` and the public `FE_*` constants.

## Risks

Risks include mismatched FPCR/FPSR bit positions, losing reserved state, accepting invalid rounding or exception bits without validation, and differences between CSKY FPU versions or simulator behavior.

## Test and Build Signals

Useful signals are CSKY cross-builds of libm with fenv enabled, ABI checks for `fenv_t`, and runtime fenv tests that exercise exception flags, enable masks, rounding modes, `FE_DFL_ENV`, and `FE_NOMASK_ENV` on the relevant FPU generation.
