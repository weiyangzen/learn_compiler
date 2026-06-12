# Research: sources/newlib-cygwin/newlib/libm/ld/math_private.h

## Purpose
This header provides private fdlibm/Newlib bit-manipulation macros and type aliases for float, double, and long-double implementations. It is part of the private support layer used by `newlib/libm/ld` sources rather than a public application header.

## Important APIs/Data Structures
Important macros, typedefs, constants, and declarations include `_MATH_PRIVATE_H_`, `NO_FPSETPREC`, `IEEE_WORD_ORDER`, `IEEE_WORD_ORDER`, `IEEE_WORD_ORDER`, `EXTRACT_WORDS`, `EXTRACT_WORD64`, `GET_HIGH_WORD`, `GET_LOW_WORD`, `INSERT_WORDS`, `INSERT_WORD64`, `SET_HIGH_WORD`, `SET_LOW_WORD`, `GET_FLOAT_WORD`, `SET_FLOAT_WORD`, `EXTRACT_LDBL80_WORDS`, `EXTRACT_LDBL128_WORDS`, `GET_LDBL_EXPSIGN`, `INSERT_LDBL80_WORDS`, `INSERT_LDBL128_WORDS`, `SET_LDBL_EXPSIGN`, `LD80C`, `LD80C`, `STRICT_ASSIGN`, `STRICT_ASSIGN`, `ENTERI`, `ENTERIT`, `RETURNI`, `ENTERV`, `RETURNV`, `ENTERI`, `ENTERIT`, `RETURNI`, `ENTERV`, `RETURNV`, `RETURNF`, `_2sum`, `_2sumF`, `_2sumF`, `_3sumF`, `nan_mix`, `nan_mix_op`, `REALPART`, `IMAGPART`, `irint`, `irint`, `i64rint`, `FFLOORF`, `FFLOOR`, `FFLOORL80`, `FFLOORL128`, `breakpoint`, `breakpoint`, `DOPRINT_SWIZZLE`, `DOPRINT_START`, `DOPRINT_END1`, `DOPRINT_END2`, `DOPRINT_START`, `DOPRINT_END1`, `DOPRINT_END2`, `DOPRINT_START`, `DOPRINT_END1`, `DOPRINT_END2`, `DOPRINT_SWIZZLE_HIGH`, `DOPRINT_START`, `DOPRINT_END1`, `DOPRINT_END2`, `DOPRINT_START`, `DOPRINT_END1`, `DOPRINT_END2`, `RETURNP`, `RETURNPI`, `RETURN2P`, `RETURN2PI`, `RETURNSP`, `RETURNSPI`, `SUM2P`, `__ieee754_sqrt`, `__ieee754_acos`, `__ieee754_acosh`, `__ieee754_log`, `__ieee754_log2`, `__ieee754_atanh`, `__ieee754_asin`, `__ieee754_atan2`, `__ieee754_exp`, `__ieee754_cosh`, `__ieee754_fmod`, `__ieee754_pow`, `__ieee754_lgamma`, `__ieee754_gamma`, `__ieee754_lgamma_r`, `__ieee754_gamma_r`, `__ieee754_log10`, `__ieee754_sinh`, `__ieee754_hypot`, `__ieee754_j0`, `__ieee754_j1`, `__ieee754_y0`, `__ieee754_y1`, `__ieee754_jn`, `__ieee754_yn`, `__ieee754_remainder`, `__ieee754_scalb`, `__ieee754_sqrtf`, `__ieee754_acosf`, `__ieee754_acoshf`, `__ieee754_logf`, `__ieee754_atanhf`, `__ieee754_asinf`, `__ieee754_atan2f`, `__ieee754_expf`, `__ieee754_coshf`, `__ieee754_fmodf`, `__ieee754_powf`, `__ieee754_lgammaf`, `__ieee754_gammaf`, `__ieee754_lgammaf_r`, `__ieee754_gammaf_r`, `__ieee754_log10f`, `__ieee754_log2f`, `__ieee754_sinhf`, `__ieee754_hypotf`, `__ieee754_j0f`, `__ieee754_j1f`, `__ieee754_y0f`, `__ieee754_y1f`, `__ieee754_jnf`, `__ieee754_ynf`, `__ieee754_remainderf`, `__ieee754_scalbf`, `double_t`, `float_t`, `which`, `which`, `union`, `union`, `union`, `union`, `which`, `union`, `IEEEl2bits`, `IEEEl2bits`, `IEEEl2bits`, `IEEEl2bits`, `IEEEl2bits`, `IEEEl2bits`, `union`, `union`, `union`, `IEEEl2bits`, `CMPLXF`, `CMPLX`, `CMPLXL`, `rnint`, `rnintf`, `rnintl`, `sizeof`, `irintd`, `irintl`. It includes `<sys/types.h>`, `<machine/endian.h>`, `<signal.h>`, `<stdio.h>` and selects implementation details with preprocessor conditionals.

## Control Flow
There is no runtime control flow. Compile-time branches choose byte order, ARM word order, 80-bit versus 128-bit long-double support, and helper definitions appropriate to the target format.

## Dependencies
The header depends on target headers such as `<machine/endian.h>`, `<sys/types.h>`, `<float.h>`, or neighboring `ld80`/`ld128` headers depending on the file. Consumers depend on its macros to inspect and modify IEEE floating-point representations safely.

## Integration Points
It is included by long-double math functions throughout `newlib/libm/ld`. It forms the private contract for bit extraction, insertion, polynomial coefficients, and kernel declarations used by fdlibm-derived algorithms.

## Risks
Incorrect format detection or word-order definitions can break every dependent long-double function. These headers also use representation-specific unions and macros, so portability depends on keeping them aligned with target ABI choices.

## Test/Build Signals
Build signals are successful compilation on targets with supported `LDBL_MANT_DIG` and endian settings. Numerical test suites for inverse trig, exponential, rounding, and nextafter-style functions provide indirect validation of these private definitions.
