# Research: sources/newlib-cygwin/winsup/cygwin/math/catanl.c

## Purpose
Instantiates long-double math entry point(s) `catanl and catanhl` from generic template headers.

## Important APIs/Data Structures
Defines `_NEW_COMPLEX_LDOUBLE` to select `long double` in `complex_internal.h`, then includes template implementation header(s): `catanh.def.h`, `catan.def.h`. No new data structure is introduced here.

## Control Flow
There is no runtime control flow in the wrapper itself; preprocessing sets `_NEW_COMPLEX_LDOUBLE` and instantiates both long-double inverse tangent templates. The included template bodies supply all executable branches.

## Dependencies
`complex_internal.h` plus included template file(s): `catanh.def.h`, `catan.def.h`. The wrapper depends on compiler complex support and the macros supplied by the shared template layer.

## Integration Points
Provides the concrete long-double translation unit for `catanl and catanhl` in the Cygwin/mingw math runtime. Build systems compile this file rather than the `.def.h` templates directly.

## Risks
The wrapper is small but order-sensitive: `_NEW_COMPLEX_LDOUBLE` must be defined before `complex_internal.h` and templates must be included in an order that does not collide on helper names.

## Test/Build Signals
Build signal is that compiling this file emits the expected `catanl and catanhl` symbol(s). Runtime tests should focus on the template behavior, especially long-double precision and special values.
