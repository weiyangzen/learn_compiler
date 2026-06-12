# Research: sources/newlib-cygwin/newlib/libm/math/sf_cos.c

## Purpose
Implements the public float libm entry point `cosf` for cosine without the separate wrapper/error-policy split used by the `w_` files.

## Important APIs/Data Structures
- Exports/defines: `cosf`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- Some or all code is guarded by `__OBSOLETE_MATH`, so availability depends on the configured newlib math mode.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The routine performs bit-level argument classification, handles fast paths and exceptional operands, then either calls lower IEEE/kernel helpers or evaluates an inline approximation for cosine.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`, `__OBSOLETE_MATH`, `__ieee754_rem_pio2f`, `__kernel_cosf`, `__kernel_sinf`.
- Uses bit/error macros or constants: `FLT_UWORD_IS_FINITE`, `GET_FLOAT_WORD`.
- Notable helper calls in this file include `__ieee754_rem_pio2f`, `__kernel_sinf`, `__kernel_cosf`, `cos`, `cosf`.

## Integration Points
- Exported directly as a libm symbol and often used by wrapper/helper code in the same directory.
- Trigonometric functions integrate with `__ieee754_rem_pio2*` plus `__kernel_sin*`, `__kernel_cos*`, or `__kernel_tan*` as needed.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.
- Argument reduction and quadrant bookkeeping are high-risk for large inputs and one-ulp accuracy.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
- Configuration coverage should include whether `__OBSOLETE_MATH` enables or excludes this implementation.
