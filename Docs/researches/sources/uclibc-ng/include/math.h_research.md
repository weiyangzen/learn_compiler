# Research: sources/uclibc-ng/include/math.h

## Purpose
Defines the public math and libm interface, including ISO C99 declarations, floating classification macros, error handling modes, constants, and comparison macros.

## Important APIs/Data Structures
Uses `bits/mathcalls.h repeatedly to declare double`, `float`, `and long-double variants. Exposes HUGE_VAL`, `INFINITY`, `NAN`, `float_t`, `double_t`, `fpclassify`, `signbit`, `isfinite`, `isnormal`, `isnan`, `isinf`, `signgam`, `_LIB_VERSION`, `struct exception`, `matherr()`, `and constants like M_PI`.

## Control Flow
Macro-driven generation changes `_Mdouble_` and `__MATH_PRECNAME` to emit prototypes for each precision. Feature macros control C99, BSD, XOPEN, SVID, GNU, long-double compatibility, and inline math.

## Dependencies
Includes `<features.h> plus bits/huge_val*.h`, `bits/inf.h`, `bits/nan.h`, `bits/mathdef.h`, `bits/mathcalls.h`, `and optionally bits/mathinline.h`.

## Integration Points
Central public header for libm and libc math users; hidden prototype macros connect declarations to internal libm symbol visibility.

## Risks
Macro-generated declarations are easy to break across precision modes. Classification macros evaluate type via `sizeof` and rely on internal `__is*` symbols.

## Test/Build Signals
Build libm with C99, XOPEN, SVID, GNU, and long-double variants; compile tests for `sin`, `sinf`, `sinl`, `fpclassify`, and comparison macros.
