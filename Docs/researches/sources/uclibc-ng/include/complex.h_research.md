# Research: sources/uclibc-ng/include/complex.h

## Purpose
This header exposes ISO C99 complex arithmetic types, constants, and complex math function prototypes.

## Important APIs/Data Structures
It defines `complex as _Complex`, `_Complex_I`, `I`, `and macro machinery __MATHCALL/__MATHDECL used to include <bits/cmathcalls.h>` for double, float, and long-double complex prototypes.

## Control Flow
There is no runtime flow. The preprocessor repeatedly configures precision macros and includes `bits/cmathcalls.h` to emit declarations for each precision family.

## Dependencies
It depends on `<features.h>`, `<bits/mathdef.h>`, `<bits/cmathcalls.h>`, `and compiler support for complex types or the GCC __complex__` spelling.

## Integration Points
Applications include this for C99 complex math APIs, while libm must provide the declared functions and aliases.

## Risks
Compiler complex support is assumed for practical use. Long-double declarations depend on `__NO_LONG_DOUBLE_MATH` and related feature settings.

## Test/Build Signals
Compile code using `double complex z = 1.0 + I; and functions such as cabs`, `cabsf`, `and cabsl` when long-double math is enabled.
