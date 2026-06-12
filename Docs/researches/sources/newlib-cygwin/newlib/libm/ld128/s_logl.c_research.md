# Research: sources/newlib-cygwin/newlib/libm/ld128/s_logl.c

## Purpose
Implements quad-precision logarithm routines including `logl`, `log1pl`, and, under `STRUCT_RETURN`, derived `log10l` and `log2l`.

## Important APIs/data structures
Public APIs include `logl` and `log1pl`; conditional APIs include `log10l` and `log2l`. The implementation uses table macros for `F`, `G`, high/low logarithm constants, polynomial coefficients `P2...`, and optional `struct ld` high/low return values.

## Control flow
`logl` handles zero, negative, subnormal, NaN, and infinity, normalizes into `[1,2)`, selects a table interval, computes a small `d`, evaluates the polynomial, and combines table plus `k*ln2` high/low parts. `log1pl` first constructs `1+x` carefully, then reuses the same table and polynomial strategy while preserving low-order input information.

## Dependencies
Depends on `fpmath.h`, `math.h`, `math_private.h`, floating-point environment macros, and long double word extraction/insertion.

## Integration points
Used directly by public libm and indirectly by `lgammal_r`, `powl`, and gamma/error routines.

## Risks
The table indexing and high/low compensation are tightly coupled. Negative/zero handling must preserve IEEE exceptions. `STRUCT_RETURN` changes internal ABI and derived-log availability.

## Test/build signals
Tests should cover zero, negative finite, NaN/Inf, subnormals, values near one, `log1pl` near zero and `-1`, table interval endpoints, and derived base conversions when enabled.
