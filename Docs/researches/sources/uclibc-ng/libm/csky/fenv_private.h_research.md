# Research: sources/uclibc-ng/libm/csky/fenv_private.h

## Purpose

This private CSKY header provides inline libm helpers for saving/restoring environments, testing exceptions, changing rounding, and temporary rounding-mode contexts.

## Important APIs and Data Structures

Important helpers mirror the ARM names with CSKY register state: `libc_feholdexcept_vfp`, `libc_fesetround_vfp`, `libc_feholdexcept_setround_vfp`, `libc_feholdsetround_vfp`, `libc_feresetround_vfp`, `libc_fetestexcept_vfp`, `libc_fesetenv_vfp`, and `libc_feupdateenv_test_vfp`. Key data structures are `fenv_t.__fpcr`, `fenv_t.__fpsr`, `struct rm_ctx`, `FE_DOWNWARD`, `FE_ALL_EXCEPT`, and `CAUSE_SHIFT`.

## Control Flow

The helpers read FPCR/FPSR, snapshot them into `fenv_t`, clear cause bits by shifting `FE_ALL_EXCEPT` through `CAUSE_SHIFT`, disable exception traps in FPCR, and conditionally restore or update registers. The update helper merges current cause flags into the saved FPSR and raises them if the new FPCR enables traps.

## Dependencies

These CSKY files depend on `<fenv.h>`, `<fpu_control.h>`, and, where exception enable/cause layout is needed, `fenv_libc.h`. Register access goes through `_FPU_GETCW`, `_FPU_SETCW`, `_FPU_GETFPSR`, and `_FPU_SETFPSR`.

## Integration Points

The header is consumed by CSKY fenv entry points and by generic libm code that uses the `libc_feholdexcept`/`libc_fesetround` macro family to protect internal computations. It maps double, float, and long-double internal helper names to the same VFP helper implementation.

## Risks

Risks include conflating FPCR enable bits with FPSR cause bits, losing reserved FPSR state on restore, and assuming `FE_DOWNWARD` is a complete rounding mask. The private helpers also depend on `struct rm_ctx` being declared by shared libm private headers.

## Test and Build Signals

Useful signals are CSKY cross-builds of libm with fenv enabled, ABI checks for `fenv_t`, and runtime fenv tests that exercise exception flags, enable masks, rounding modes, `FE_DFL_ENV`, and `FE_NOMASK_ENV` on the relevant FPU generation.
