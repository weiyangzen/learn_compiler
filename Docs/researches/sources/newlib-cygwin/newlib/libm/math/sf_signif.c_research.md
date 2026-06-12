# Research: sources/newlib-cygwin/newlib/libm/math/sf_signif.c

## Purpose
Implements the public float libm entry point `significandf` for significand extraction without the separate wrapper/error-policy split used by the `w_` files.

## Important APIs/Data Structures
- Exports/defines: `significandf`.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The routine performs bit-level argument classification, handles fast paths and exceptional operands, then either calls lower IEEE/kernel helpers or evaluates an inline approximation for significand extraction.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`, `__ieee754_scalbf`.

## Integration Points
- Exported directly as a libm symbol and often used by wrapper/helper code in the same directory.
- Uses the same fdlibm helper and bit-manipulation conventions as neighboring math sources.

## Risks
- Main risk is preserving fdlibm compatibility for exceptional values and rounding-sensitive coefficients.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
