# Research: sources/newlib-cygwin/newlib/libm/ld128/k_expl.h

## Purpose
Provides ld128 exponential kernel constants, table data, and helper routines used by `expl`, `expm1l`, and `tanhl`.

## Important APIs/Data Structures
Defines `INTERVALS`, `LOG2_INTERVALS`, reduction constants `INV_L`, `L1`, `L2`, polynomial coefficients `A2` through `A10`, and a 128-entry table of split `2^(i/128)` values.

## Control Flow
The header supplies table-driven reduction/evaluation support rather than a standalone public function in the visible portion. Consumers reduce by `ln2/128`, evaluate a short polynomial near zero, and reconstruct using table entries.

## Dependencies
Depends on long-double exponent layout macros and is included from source files that provide surrounding math-private helpers.

## Integration Points
Shared by ld128 `s_expl.c` and by generic `s_tanhl.c` through `k_hexpl()`.

## Risks
Because it is a header with data and inline helpers, inclusion discipline matters. Table precision, alignment, and exact split constants are core accuracy assumptions.

## Test/Build Signals
Build should not emit duplicate external data when included as intended. Tests should cover `expl`, `expm1l`, and `tanhl` reductions across table interval boundaries.
