# Research: sources/newlib-cygwin/newlib/libm/machine/pru/fpclassifyf.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/pru/fpclassifyf.c` provides the PRU ABI wrapper `__pruabi_fpclassifyf` for `fpclassify` on `float` values. GCC normally emits inline/simple operations for this classification, but the symbol is required for compatibility with TI CLPRU objects.

## Important APIs/Data Structures

- Public ABI symbol: `__pruabi_fpclassifyf(float a)`.
- Delegated operation: C library macro/function `fpclassify(a)`.
- Return type: `int`, matching classification/predicate APIs.
- Header dependency: `<math.h>`.

## Control Flow

The wrapper simply returns `fpclassify(a)`. There is no local bit decoding, no errno handling, and no branching beyond whatever `<math.h>` expands for the classification macro.

## Dependencies

It depends on Newlib's `<math.h>` classification macros and the PRU ABI name expected by external objects.

## Integration Points

The PRU `Makefile.inc` includes this file so libm can satisfy links from mixed GCC/TI toolchains or libraries that call the ABI helper directly.

## Risks

The wrapper must keep the exact ABI symbol and argument type; a float/double mismatch would corrupt calls from external objects. Behavior follows the compiler/Newlib classification macros, so any macro semantic change propagates here.

## Test/Build Signals

Build signals include a visible `{public}` symbol in PRU libm. Runtime tests should compare the wrapper against direct `{macro}` for zero, normal, subnormal, infinity, quiet/signaling NaN, and negative values.
