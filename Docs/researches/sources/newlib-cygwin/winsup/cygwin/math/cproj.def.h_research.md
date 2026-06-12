# Research: sources/newlib-cygwin/winsup/cygwin/math/cproj.def.h

## Purpose
Defines the generic `cproj` implementation for complex projection to the Riemann sphere across float, double, and long-double instantiations.

## Important APIs/Data Structures
Primary API is `__FLT_ABI(cproj)(__FLT_TYPE __complex__ z)`, returning `__FLT_TYPE __complex__`. The implementation uses `__real__`/`__imag__` lanes, `fpclassify` classes, `__FLT_CST`, `__FLT_NAN`, `__FLT_HUGE_VAL`, and suffixed libm calls through `__FLT_ABI(...)`.

## Control Flow
The function returns finite inputs unchanged and maps any infinite component to infinity plus signed zero imaginary part. Special cases are handled before the ordinary formula so IEEE exceptional values remain explicit.

## Dependencies
This template depends on `complex_internal.h` being included by the instantiating translation unit so `__FLT_TYPE`, `__FLT_ABI`, constants, and libm ABI suffixes are defined. It uses compiler complex lvalue accessors (`__real__`, `__imag__`) and standard math classification/functions.

## Integration Points
Included by type-specific wrapper files to emit concrete ABI symbols such as long-double `cprojl` variants. It is not a standalone translation unit.

## Risks
Complex branch cuts, signed zero, NaN payload/sign propagation, and infinity combinations are observable API behavior. Template macro misuse can instantiate the wrong type or call the wrong libm suffix.

## Test/Build Signals
Build signal is successful inclusion from a wrapper with one `_NEW_COMPLEX_*` selector set. Numeric tests should cover finite quadrants, branch cuts, signed zeros, infinities, NaNs, and conjugate symmetry where mathematically applicable.
