# Research: sources/uclibc-ng/libm/math_private.h

## Purpose
This shared libm private header provides fdlibm-style bit access macros, hidden prototypes for IEEE/kernel math functions, and compiler barriers used by the scalar math sources in this batch.

## Important APIs/Data Structures
Includes: `endian.h`, `sys/types.h. Defines/macros: _MATH_PRIVATE_H_`, `EXTRACT_WORDS`, `GET_HIGH_WORD`, `GET_LOW_WORD`, `INSERT_WORDS`, `SET_HIGH_WORD`, `SET_LOW_WORD`, `GET_FLOAT_WORD`, `SET_FLOAT_WORD`, `math_opt_barrier`, `math_force_eval`, `math_opt_barrier`, `math_force_eval`, `math_opt_barrier`, `math_force_eval. Extern declarations: __ieee754_sqrt`, `__ieee754_acos`, `__ieee754_acosh`, `__ieee754_log`, `__ieee754_log2`, `__ieee754_atanh`, `__ieee754_asin`, `__ieee754_atan2`, `__ieee754_exp`, `__ieee754_exp10`, `__ieee754_cosh`, `__ieee754_fmod`, `__ieee754_pow`, `__ieee754_lgamma_r`, `__ieee754_gamma_r`, `__ieee754_lgamma`, `__ieee754_gamma`, `__ieee754_log10`, `__ieee754_sinh`, `__ieee754_hypot. Notable implementation terms: __asm__`, `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, `SET_HIGH_WORD`, `SET_LOW_WORD`, `GET_FLOAT_WORD`, `SET_FLOAT_WORD`, `math_force_eval`, `math_opt_barrier`, `attribute_hidden`.

## Control Flow
The header has compile-time control flow through endian, ARM FPA/VFP/Maverick, long-double, and compiler/architecture conditionals. Runtime code is not executed here, but the macros expand into local unions, inline assembly barriers, or volatile stores at call sites.

## Dependencies
This header depends on included public or internal headers (`endian.h`, `sys/types.h`) and on the architecture/compiler providing the register or inline-assembly features named by its macros. It is itself a dependency of neighboring libm C files rather than a linked object.

## Integration Points
The scalar files such as `s_erf.c`, `s_log1p.c`, `s_modf.c`, `and classification helpers depend on GET_HIGH_WORD`, `EXTRACT_WORDS`, and related macros to inspect IEEE-754 layouts without type-punning through raw pointers.

## Risks
The largest risk is ABI/layout sensitivity: wrong endian or ARM floating-word ordering changes numerical classification and reconstruction across many libm functions. Compiler barrier macros also need to preserve exception and evaluation semantics without causing excess code generation.

## Test/Build Signals
Build signals include successful compilation of every including libm translation unit under the relevant architecture. Runtime signals come from libm/fenv tests that verify exception flags, rounding mode changes, NaN/Inf classification, and preservation/restoration of floating-point environments.
