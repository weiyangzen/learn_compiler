# Research: sources/newlib-cygwin/newlib/libm/math/w_drem.c

## Purpose
Wraps the IEEE/helper implementation behind the public double API `drem` and applies newlib/fdlibm error semantics for BSD remainder alias.

## Important APIs/Data Structures
- Exports/defines: `drem`.
- Important local tables/constants include `drem`.

## Control Flow
The wrapper calls the underlying IEEE or helper function first, returns that value directly for IEEE mode or non-exceptional input, and otherwise maps domain/range cases to `errno`, `HUGE_VAL`, NaN, or `__kernel_standard` behavior as appropriate.

## Dependencies
- Includes `fdlibm.h`.

## Integration Points
- Public `<math.h>` callers reach this file through the exported wrapper name.
- It depends on the matching `__ieee754_*` implementation and the fdlibm `_LIB_VERSION`/`_IEEE_LIBM` policy switches.

## Risks
- Error-policy branches can diverge from raw IEEE results; changes need checks for `errno`, `_IEEE_LIBM`, and legacy `_LIB_VERSION` modes.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should cover normal values plus domain/range inputs and assert both return values and `errno` behavior where applicable.
