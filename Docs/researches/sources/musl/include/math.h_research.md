# Research: sources/musl/include/math.h

## Purpose
Declares the ISO C/POSIX mathematical function family, floating-point classification predicates, constants, and type-generic comparison macros. The file has 442 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `__fpclassify`, `__fpclassifyf`, `__fpclassifyl`, `__signbit`, `__signbitf`, `__signbitl`, `acos`, `acosf`, `acosl`, `acosh`, `acoshf`, `acoshl`, `asin`, `asinf`, `asinl`, `asinh`, `asinhf`, `asinhl`, plus 191 more. Inline helpers include `__FLOAT_BITS`, `__DOUBLE_BITS`. Extern objects include `signgam`. Representative object-like macros/constants include `NAN`, `INFINITY`, `HUGE_VALF`, `MATH_ERRNO`, `MATH_ERREXCEPT`, `math_errhandling`, `FP_ILOGB0`, `FP_NAN`, `FP_INFINITE`, `FP_ZERO`, `FP_SUBNORMAL`, `FP_NORMAL`, `FP_FAST_FMA`, `FP_FAST_FMAF`, `FP_FAST_FMAL`, `MAXFLOAT`, `M_E`, `M_LOG2E`, `M_LOG10E`, `M_LN2`, plus 7 more. Function-like macros include `NAN`, `HUGE_VAL`, `HUGE_VALL`, `FP_ILOGBNAN`, `fpclassify`, `isinf`, `isnan`, `isnormal`, `isfinite`, `signbit`, `isunordered`, `isless`, `islessequal`, `islessgreater`, `isgreater`, `isgreaterequal`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile. The only executable bodies are static inline helpers, so callers receive simple conversion/classification code at compile time. Several macros perform compile-time dispatch or expression rewriting rather than calling through an out-of-line function.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `float_t`, `double_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_XOPEN_SOURCE`, `__cplusplus`.

## Integration Points
Integrates compiler builtins, `bits/alltypes.h` floating typedefs, libm implementations, and C/POSIX feature guards.

## Risks
Classification macros inspect floating bit layouts and dispatch by `sizeof`; unusual long-double ABIs and side-effecting macro arguments are the main compatibility hazards.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/math.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations. Math tests should exercise classification macros with NaN, infinities, zeros, subnormals, normal values, and all supported floating formats.
