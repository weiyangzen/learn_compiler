# Research: sources/newlib-cygwin/newlib/libm/machine/arm/sf_nearbyint.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/arm/sf_nearbyint.c` provides an ARMv8 VFP implementation of `nearbyintf` for `float` values, with a direct include of the generic Newlib implementation when hardware support is unavailable.

## Important APIs/Data Structures

- Public entry point: `nearbyintf(float x)`.
- Hardware instruction: `vrintr.f32`.
- Feature guard: `__ARM_ARCH >= 8 && (__ARM_FP & 0x4) && !defined(__SOFTFP__)`.
- Fallback source: `../../common/sf_nearbyint.c`.

## Control Flow

The optimized path loads the argument into a VFP register, executes `vrintr.f32` with volatile inline assembly, and returns the rounded result. The fallback path includes the generic math/common source into the translation unit.

## Dependencies

It depends on `<math.h>`, ARMv8 VFP rounding instructions, and the generic fallback source for older or soft-float builds.

## Integration Points

This file is an ARM machine override for libm's rounding family and is selected by the ARM `Makefile.inc` source list.

## Risks

Rounding instructions differ in whether they obey the current rounding mode and whether they raise inexact; mapping the wrong instruction to the public API would produce subtle standards failures. The feature guard must prevent invalid assembly on older ARM or soft-float targets.

## Test/Build Signals

Build signals include successful ARMv8 hard-float assembly and fallback compilation elsewhere. Test signals compare halfway values, negative values, large integral values, NaNs, infinities, and inexact exception behavior against the generic implementation.
