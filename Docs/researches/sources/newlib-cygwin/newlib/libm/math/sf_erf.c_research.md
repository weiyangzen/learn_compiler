# Research: sources/newlib-cygwin/newlib/libm/math/sf_erf.c

## Purpose
Implements the public float libm entry point `erff, erfcf` for error function and complementary error function without the separate wrapper/error-policy split used by the `w_` files.

## Important APIs/Data Structures
- Exports/defines: `erff`, `erfcf`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The routine performs bit-level argument classification, handles fast paths and exceptional operands, then either calls lower IEEE/kernel helpers or evaluates an inline approximation for error function and complementary error function.

## Dependencies
- Includes `fdlibm.h`, `math_config.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`, `__ieee754_expf`, `__math_uflow`.
- Uses bit/error macros or constants: `FLT_UWORD_IS_FINITE`, `GET_FLOAT_WORD`, `SET_FLOAT_WORD`.
- Notable helper calls in this file include `__ieee754_expf`.

## Integration Points
- Exported directly as a libm symbol and often used by wrapper/helper code in the same directory.
- Uses the same fdlibm helper and bit-manipulation conventions as neighboring math sources.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
