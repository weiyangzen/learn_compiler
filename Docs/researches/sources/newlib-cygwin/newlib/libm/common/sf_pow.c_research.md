# Research: sources/newlib-cygwin/newlib/libm/common/sf_pow.c

## Purpose
`sf_pow.c` implements or conditionally exposes power function for float in newlib libm. The file is part of the common fdlibm-derived layer, with precision selected by the `s_`, `sf_`, or long-double naming convention.

## Important APIs/Data Structures
- Exported or local callable symbols visible in the file include `checkint`, `zeroinfnan`, `powf`.
- Includes: "fdlibm.h", <math.h>, <stdint.h>, "math_config.h".
- Key preprocessor controls/constants: !__OBSOLETE_MATH, N (1 << POWF_LOG2_TABLE_BITS), T __powf_log2_data.tab, A __powf_log2_data.poly, OFF 0x3f330000, N (1 << EXP2F_TABLE_BITS), T __exp2f_data.tab, SIGN_BIAS (1 << (EXP2F_TABLE_BITS + 11)).
- The implementation relies on IEEE representation helpers from `fdlibm.h` or `math_config.h` to inspect exponent, sign, and mantissa fields directly.

## Control Flow
`powf` first classifies zero, subnormal, negative, infinite, and NaN inputs, determines whether a negative base has an integral exponent, computes `log2(x)` through a table-polynomial helper, multiplies by `y`, and reconstructs the result with the internal `exp2` helper while routing exceptional ranges through math error helpers.

## Dependencies
The file depends on "fdlibm.h", <math.h>, <stdint.h>, "math_config.h". Companion calls or helpers observed in the source include log, log2, log1p, exp2.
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
