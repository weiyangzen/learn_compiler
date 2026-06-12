# Research: sources/newlib-cygwin/newlib/libm/common/sf_log.c

## Purpose
`sf_log.c` implements or conditionally exposes natural logarithm for float in newlib libm. The file is part of the common fdlibm-derived layer, with precision selected by the `s_`, `sf_`, or long-double naming convention.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `logf`.
- Includes: "fdlibm.h", <math.h>, <stdint.h>, "math_config.h".
- Key preprocessor controls/constants: !__OBSOLETE_MATH, T __logf_data.tab, A __logf_data.poly, Ln2 __logf_data.ln2, N (1 << LOGF_TABLE_BITS), OFF 0x3f330000, WANT_ROUNDING.
- The implementation relies on IEEE representation helpers from `fdlibm.h` or `math_config.h` to inspect exponent, sign, and mantissa fields directly.

## Control Flow
The float logarithm path decodes the argument bits, normalizes subnormals, handles zero, negative, infinity, and NaN, then splits the normalized mantissa into a table interval. It combines a table log constant with a polynomial over the residual.

## Dependencies
The file depends on "fdlibm.h", <math.h>, <stdint.h>, "math_config.h". Companion calls or helpers observed in the source include log, logf, log1p.
`__OBSOLETE_MATH` gates whether the legacy fdlibm implementation is compiled instead of newer shared implementations elsewhere in the libm tree.
Math error behavior is integrated through `errno`, `WANT_ERRNO`, or `__math_*` helpers where overflow, underflow, divide-by-zero, or invalid results require library-visible signaling.

## Integration Points
The exported symbol is part of newlib `libm` and is selected by the build for the target precision model. Public callers reach it through `<math.h>`, while internal code relies on fdlibm helper macros for exact IEEE behavior.

## Risks
- Bit-field assumptions are sensitive to IEEE layout, endianness helpers, and target-specific `float` or `long double` formats.
- Exceptional paths must keep errno and floating-point exception behavior aligned with C/POSIX expectations.

## Test/Build Signals
- Compile under the relevant precision and feature macros, especially `_DOUBLE_IS_32BITS`, `_LDBL_EQ_DBL`, and `__OBSOLETE_MATH` when they appear in the file.
- Exercise normal values plus signed zero, subnormal, infinity, NaN, overflow or underflow thresholds, and rounding-mode-sensitive cases where applicable.
