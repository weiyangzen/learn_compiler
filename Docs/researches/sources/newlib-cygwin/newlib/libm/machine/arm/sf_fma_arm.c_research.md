# Research: sources/newlib-cygwin/newlib/libm/machine/arm/sf_fma_arm.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/arm/sf_fma_arm.c` provides the ARM fused multiply-add implementation for `fmaf` when the build configuration says the hardware path is fast and available.

## Important APIs/Data Structures

- Public entry point: `fmaf(float x, float y, float z)`.
- Hardware instruction: `vfma.f32`.
- Feature macro: `HAVE_FAST_FMAF` from `math_config.h`.
- Uses a read/write VFP register constraint for the accumulator `z`.

## Control Flow

When `HAVE_FAST_FMAF` is true, the function executes `vfma.f32` to compute `z + x*y` as a single fused operation and returns the accumulator. When the macro is false, this file emits no function and another libm implementation must provide the symbol.

## Dependencies

It depends on `<math.h>`, `math_config.h`, compiler support for ARM VFP inline assembly, and build-time feature detection of fast FMA support.

## Integration Points

The file is pulled in by ARM `Makefile.inc` and provides the machine-specific FMA fast path used by public libm calls.

## Risks

FMA semantics require one final rounding, so replacing it with multiply plus add would be incorrect. Conversely, compiling this file when the instruction is unavailable causes assembler failures. Exception and NaN propagation should match the architecture instruction semantics.

## Test/Build Signals

Build signals include `{macro}` being set only for suitable ARM targets and clean linkage to a single `{api}` provider. Runtime tests should include cancellation, overflow, subnormal, signed-zero, NaN, and infinity cases where fused and unfused results can differ.
