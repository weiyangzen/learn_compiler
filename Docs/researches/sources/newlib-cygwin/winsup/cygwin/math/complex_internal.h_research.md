# Research: sources/newlib-cygwin/winsup/cygwin/math/complex_internal.h

## Purpose
Provides the generic type-selection layer for complex math templates, mapping `_NEW_COMPLEX_FLOAT`, `_NEW_COMPLEX_DOUBLE`, and `_NEW_COMPLEX_LDOUBLE` to concrete C types, ABI suffixes, constants, NaN values, and log limits.

## Important APIs/Data Structures
Defines `__FLT_TYPE`, `__FLT_ABI(N)`, `__FLT_CST(N)`, `__FLT_EPSILON`, `__FLT_NAN`, `__FLT_HUGE_VAL`, PI constants, max/min log constants, and report-name helpers consumed by `.def.h` templates.

## Control Flow
The header first normalizes Cygwin import macros, includes `<math.h>` and `<complex.h>`, fills missing long-double constants, then selects exactly one floating type branch. If no branch macro is set it emits a preprocessor error.

## Dependencies
Depends on compiler complex support, libm declarations, and builtins for NaN constants. It is included by long-double wrapper `.c` files and several real/complex `.def.h` templates.

## Integration Points
This is the integration pivot between generic template code and exported functions such as `catanl`, `cexpl`, `powl`, `sinl`, and `logl`.

## Risks
Any change to suffix or constant macros changes every instantiated function. Long-double constants must match the platform ABI or range checks and branch cuts can shift.

## Test/Build Signals
Build coverage should instantiate each type selector at least once. Numeric tests should emphasize branch cuts, signed zero, NaN/infinity propagation, and overflow/underflow thresholds.
