# Research: sources/musl/include/float.h

## Purpose
Defines C floating-point model limits and evaluation constants for `float`, `double`, and `long double`. The file has 52 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `__flt_rounds`. Representative object-like macros/constants include `FLT_RADIX`, `FLT_TRUE_MIN`, `FLT_MIN`, `FLT_MAX`, `FLT_EPSILON`, `FLT_MANT_DIG`, `FLT_MAX_EXP`, `FLT_HAS_SUBNORM`, `FLT_DIG`, `FLT_DECIMAL_DIG`, `FLT_MAX_10_EXP`, `DBL_TRUE_MIN`, `DBL_MIN`, `DBL_MAX`, `DBL_EPSILON`, `DBL_MANT_DIG`, `DBL_MAX_EXP`, `DBL_HAS_SUBNORM`, `DBL_DIG`, `DBL_DECIMAL_DIG`, plus 3 more. Function-like macros include `FLT_ROUNDS`, `FLT_MIN_EXP`, `FLT_MIN_10_EXP`, `DBL_MIN_EXP`, `DBL_MIN_10_EXP`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `bits/float.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `bits/float.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/float.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
