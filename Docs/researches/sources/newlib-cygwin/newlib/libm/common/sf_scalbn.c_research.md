# Research: sources/newlib-cygwin/newlib/libm/common/sf_scalbn.c

## Purpose
`sf_scalbn.c` implements or conditionally exposes scale by power of two from int exponent for float in newlib libm. The file is part of the common fdlibm-derived layer, with precision selected by the `s_`, `sf_`, or long-double naming convention.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `scalbnf`, `scalbn`.
- Includes: "fdlibm.h", <limits.h>, <float.h>.
- Key preprocessor controls/constants: INT_MAX > 50000, OVERFLOW_INT 50000, OVERFLOW_INT 30000, __STDC__, __STDC__, _DOUBLE_IS_32BITS, __STDC__.
- The implementation relies on IEEE representation helpers from `fdlibm.h` or `math_config.h` to inspect exponent, sign, and mantissa fields directly.

## Control Flow
The control path follows the fdlibm/newlib pattern for scale by power of two from int exponent for float: classify exceptional inputs early, manipulate IEEE fields or call a companion libm primitive, compute the nominal result, and preserve required sign, errno, and floating-point exception behavior where the source supports it.

## Dependencies
The file depends on "fdlibm.h", <limits.h>, <float.h>. Companion calls or helpers observed in the source include scalbn.
`_DOUBLE_IS_32BITS` changes whether the double implementation is emitted, avoiding duplicate code on targets where double and float are represented the same way.

## Integration Points
The exported symbol is part of newlib `libm` and is selected by the build for the target precision model. Public callers reach it through `<math.h>`, while internal code relies on fdlibm helper macros for exact IEEE behavior.

## Risks
- Bit-field assumptions are sensitive to IEEE layout, endianness helpers, and target-specific `float` or `long double` formats.

## Test/Build Signals
- Compile under the relevant precision and feature macros, especially `_DOUBLE_IS_32BITS`, `_LDBL_EQ_DBL`, and `__OBSOLETE_MATH` when they appear in the file.
- Exercise normal values plus signed zero, subnormal, infinity, NaN, overflow or underflow thresholds, and rounding-mode-sensitive cases where applicable.
