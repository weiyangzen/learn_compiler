# Research: sources/newlib-cygwin/newlib/libm/machine/arm/ef_sqrt.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/arm/ef_sqrt.c` provides the ARM hardware square-root implementation for `float` inputs when the selected multilib has VFP support, otherwise it includes the generic fdlibm square-root source.

## Important APIs/Data Structures

- Public/internal entry point: `__ieee754_sqrtf(float x)`.
- Hardware instruction: `vsqrt.f32`.
- Feature guard: `(__ARM_FP & 0x4) && !defined(__SOFTFP__)`.
- Fallback source: `../../math/ef_sqrt.c`.

## Control Flow

The hard-float path moves the input through VFP registers, executes the square-root instruction, and returns the result. For pre-ARMv6 double/single code it uses an early-clobber output constraint to avoid the documented VFP9 erratum hazard. The fallback path compiles the generic Newlib implementation directly into this translation unit.

## Dependencies

It depends on `<math.h>`, GCC inline assembly constraints for VFP registers, `__ARM_FP`, `__ARM_ARCH`, and the generic fdlibm source for unsupported configurations.

## Integration Points

This file supplies the machine override for fdlibm's `__ieee754_sqrt*` used by public `sqrt` wrappers and other libm functions.

## Risks

The instruction path must preserve IEEE exceptions and NaN behavior expected by libm. Constraint mistakes can miscompile on older VFP cores, while the feature guard must exclude soft-float builds that lack VFP registers.

## Test/Build Signals

Build signals include hard-float ARM assembly accepting `{instr}` and soft-float/unsupported builds falling back cleanly. Test signals compare `sqrt*` over negative, zero, subnormal, normal, infinity, and NaN inputs with expected exception behavior.
