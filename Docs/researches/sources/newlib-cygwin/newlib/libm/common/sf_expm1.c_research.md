# Research: sources/newlib-cygwin/newlib/libm/common/sf_expm1.c

## Purpose
`sf_expm1.c` implements or conditionally exposes exp(x)-1 for float in newlib libm. The file is part of the common fdlibm-derived layer, with precision selected by the `s_`, `sf_`, or long-double naming convention.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `expm1f`, `expm1`.
- Includes: "fdlibm.h", "math_config.h".
- Key preprocessor controls/constants: __v810__, const, __STDC__, __STDC__, _DOUBLE_IS_32BITS, __STDC__.
- The implementation relies on IEEE representation helpers from `fdlibm.h` or `math_config.h` to inspect exponent, sign, and mantissa fields directly.

## Control Flow
The Arm-derived float implementation screens overflow, underflow, infinities, and NaNs, reduces the argument to a small interval using table-scaled powers of two, evaluates a short polynomial, and reconstructs the final float from table bits plus the polynomial result.

## Dependencies
The file depends on "fdlibm.h", "math_config.h". Companion calls or helpers observed in the source include exp, expm1.
`_DOUBLE_IS_32BITS` changes whether the double implementation is emitted, avoiding duplicate code on targets where double and float are represented the same way.
Math error behavior is integrated through `errno`, `WANT_ERRNO`, or `__math_*` helpers where overflow, underflow, divide-by-zero, or invalid results require library-visible signaling.

## Integration Points
The exported symbol is part of newlib `libm` and is selected by the build for the target precision model. Public callers reach it through `<math.h>`, while internal code relies on fdlibm helper macros for exact IEEE behavior.

## Risks
- Bit-field assumptions are sensitive to IEEE layout, endianness helpers, and target-specific `float` or `long double` formats.
- Exceptional paths must keep errno and floating-point exception behavior aligned with C/POSIX expectations.

## Test/Build Signals
- Compile under the relevant precision and feature macros, especially `_DOUBLE_IS_32BITS`, `_LDBL_EQ_DBL`, and `__OBSOLETE_MATH` when they appear in the file.
- Exercise normal values plus signed zero, subnormal, infinity, NaN, overflow or underflow thresholds, and rounding-mode-sensitive cases where applicable.
