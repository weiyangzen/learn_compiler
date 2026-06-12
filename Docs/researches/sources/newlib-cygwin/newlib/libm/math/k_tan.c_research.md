# Research: sources/newlib-cygwin/newlib/libm/math/k_tan.c

## Purpose
Provides the internal double trigonometric kernel `__kernel_tan` used after callers have reduced arguments to a small interval. It is not a public libm API.

## Important APIs/Data Structures
- Exports/defines: `__kernel_tan`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The kernel assumes a bounded input range, evaluates carefully chosen polynomial coefficients, and uses correction terms or quadrant flags supplied by the caller to return the requested tangent value.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`, `__kernel_tan`.
- Uses bit/error macros or constants: `GET_HIGH_WORD`, `GET_LOW_WORD`, `SET_LOW_WORD`.
- Notable helper calls in this file include `__kernel_tan`.

## Integration Points
- Called by higher-level sine/cosine/tangent code after `__ieee754_rem_pio2*` range reduction.
- The function contract assumes reduced arguments, so callers are responsible for quadrant selection and large-argument handling.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.
- Kernel accuracy depends on callers honoring the reduced-argument contract; using it on unreduced input can produce large errors.
- Argument reduction and quadrant bookkeeping are high-risk for large inputs and one-ulp accuracy.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should compare callers over reduced intervals and include quadrant/correction-term cases from the public trig functions.
