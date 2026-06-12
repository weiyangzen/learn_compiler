# Research: sources/newlib-cygwin/newlib/libm/math/w_gamma.c

## Purpose
Wraps the IEEE/helper implementation behind the public double API `gamma` and applies newlib/fdlibm error semantics for gamma compatibility entry point.

## Important APIs/Data Structures
- Exports/defines: `gamma`.
- Important local tables/constants include `gamma`, `gamma_r`, `gammaf`, `gammaf_r`, `lgamma`, `lgamma_r`, `lgammaf`, `lgammaf_r`, `tgamma`, `tgammaf`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The wrapper calls the underlying IEEE or helper function first, returns that value directly for IEEE mode or non-exceptional input, and otherwise maps domain/range cases to `errno`, `HUGE_VAL`, NaN, or `__kernel_standard` behavior as appropriate.

## Dependencies
- Includes `math.h`, `fdlibm.h`, `reent.h`, `errno.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`.
- Uses bit/error macros or constants: `EDOM`, `ERANGE`, `HUGE_VAL`, `errno`.
- Notable helper calls in this file include `gamma_r`, `lgamma_r`, `gammaf_r`, `lgammaf_r`, `log`, `exp`.

## Integration Points
- Public `<math.h>` callers reach this file through the exported wrapper name.
- It depends on the matching `__ieee754_*` implementation and the fdlibm `_LIB_VERSION`/`_IEEE_LIBM` policy switches.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.
- Error-policy branches can diverge from raw IEEE results; changes need checks for `errno`, `_IEEE_LIBM`, and legacy `_LIB_VERSION` modes.
- Overflow/underflow thresholds are part of the ABI-visible behavior and should not be adjusted casually.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should cover normal values plus domain/range inputs and assert both return values and `errno` behavior where applicable.
