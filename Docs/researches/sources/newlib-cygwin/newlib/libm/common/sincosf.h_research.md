# Research: sources/newlib-cygwin/newlib/libm/common/sincosf.h

## Purpose
`sincosf.h` declares and defines inline support routines for sincosf range reduction and polynomial evaluation. It is a shared internal header for the float trigonometric sources in this subset.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `sincosf_poly`, `sinf_poly`, `reduce_fast`, `reduce_large`.
- Includes: <stdint.h>, <math.h>, "math_config.h".
- Key preprocessor controls/constants: TOINT_INTRINSICS.
- The implementation relies on IEEE representation helpers from `fdlibm.h` or `math_config.h` to inspect exponent, sign, and mantissa fields directly.

## Control Flow
Inline helpers first inspect the high bits of a float argument, perform either fast or large-argument range reduction, then feed reduced values to sine/cosine polynomial evaluators. The header leaves final public API dispatch to the `.c` files that include it.

## Dependencies
The file depends on <stdint.h>, <math.h>, "math_config.h". Companion calls or helpers observed in the source include mostly bit operations, constants, or build variables rather than nested libm calls.

## Integration Points
The header integrates with `sinf.c`, `sincosf.c`, and the data table source. Changes to inline contracts affect every float trigonometric entry point that includes it.

## Risks
- Bit-field assumptions are sensitive to IEEE layout, endianness helpers, and target-specific `float` or `long double` formats.

## Test/Build Signals
- Compile under the relevant precision and feature macros, especially `_DOUBLE_IS_32BITS`, `_LDBL_EQ_DBL`, and `__OBSOLETE_MATH` when they appear in the file.
- Exercise normal values plus signed zero, subnormal, infinity, NaN, overflow or underflow thresholds, and rounding-mode-sensitive cases where applicable.
