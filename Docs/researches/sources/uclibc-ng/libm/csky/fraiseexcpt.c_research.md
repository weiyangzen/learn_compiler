# Research: sources/uclibc-ng/libm/csky/fraiseexcpt.c

## Purpose

`feraiseexcept` raises requested CSKY floating-point exceptions by executing FPU operations selected for each flag.

## Important APIs and Data Structures

The API is `feraiseexcept(int excepts)`. It uses inline assembly, `FLT_MAX`, `FLT_MIN`, `HUGE_VALF`, optional `__FE_DENORMAL`, and separate constraints for `__csky_fpuv1__` versus newer FPU variants.

## Control Flow

It checks each requested exception in order, executing invalid, divide-by-zero, overflow, underflow, inexact, and optionally denormal-producing operations. The FPUv1 path uses different assembly operands and a scratch integer register.

## Dependencies

It depends on `<fenv.h>`, `fenv_libc.h`, `<fpu_control.h>`, `<float.h>`, `<math.h>`, and compiler support for CSKY FPU inline-assembly constraints.

## Integration Points

The file participates in the CSKY architecture libm fenv implementation selected by `csky/Makefile.arch` when `UCLIBC_HAS_FENV=y`. It must match CSKY `fenv_t` fields `__fpcr` and `__fpsr` and the public `FE_*` constants.

## Risks

Risks include FPU-generation-specific assembly constraints, exception ordering differences, and operations that may raise coupled flags such as overflow plus inexact. The denormal path is only present outside `__csky_fpuv1__`.

## Test and Build Signals

Useful signals are CSKY cross-builds of libm with fenv enabled, ABI checks for `fenv_t`, and runtime fenv tests that exercise exception flags, enable masks, rounding modes, `FE_DFL_ENV`, and `FE_NOMASK_ENV` on the relevant FPU generation.
