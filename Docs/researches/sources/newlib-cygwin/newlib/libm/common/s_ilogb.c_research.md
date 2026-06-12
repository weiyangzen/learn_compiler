# Research: sources/newlib-cygwin/newlib/libm/common/s_ilogb.c

## Purpose
`s_ilogb.c` implements or conditionally exposes integer exponent extraction for double in newlib libm. The file is part of the common fdlibm-derived layer, with precision selected by the `s_`, `sf_`, or long-double naming convention.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `ilogb`, `ilogbf`.
- Includes: <math.h>, <limits.h>, "fdlibm.h".
- Key preprocessor controls/constants: _DOUBLE_IS_32BITS, __STDC__, FP_ILOGBNAN != INT_MAX.
- The implementation relies on IEEE representation helpers from `fdlibm.h` or `math_config.h` to inspect exponent, sign, and mantissa fields directly.

## Control Flow
The control path follows the fdlibm/newlib pattern for integer exponent extraction for double: classify exceptional inputs early, manipulate IEEE fields or call a companion libm primitive, compute the nominal result, and preserve required sign, errno, and floating-point exception behavior where the source supports it.

## Dependencies
The file depends on <math.h>, <limits.h>, "fdlibm.h". Companion calls or helpers observed in the source include mostly bit operations, constants, or build variables rather than nested libm calls.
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
