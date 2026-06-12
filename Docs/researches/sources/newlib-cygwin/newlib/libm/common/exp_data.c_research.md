# Research: sources/newlib-cygwin/newlib/libm/common/exp_data.c

## Purpose
`exp_data.c` defines the shared constant table and polynomial coefficients used by the non-obsolete double-precision `exp`, `exp2`, and `pow` exponential paths.

## Important APIs/Data Structures
The exported hidden object is `const struct exp_data __exp_data`. It contains `invln2N`, argument-reduction shifts, split `-ln2/N` constants, polynomial coefficients for `exp` and `exp2`, and the `tab` array containing tail and scale bits for table-based exponent reconstruction.

## Control Flow
There is no runtime control flow beyond constant initialization. Preprocessor conditionals select coefficient blocks according to `EXP_TABLE_BITS`, `EXP_POLY_ORDER`, `EXP2_POLY_ORDER`, `EXP_POLY_WIDE`, `EXP2_POLY_WIDE`, and `EXP_USE_TOINT_NARROW`.

## Dependencies
The file depends on `fdlibm.h`, `math_config.h`, and the compile-time constants that define the shape of `struct exp_data`.

## Integration Points
`exp.c`, `exp2.c`, and `pow.c` access this data through macros. The table layout must exactly match `math_config.h` and the indexing assumptions in those algorithms.

## Risks
Any mismatch between table size, polynomial order, and algorithm macros can produce wrong results or out-of-bounds access. Constants are precision-critical; formatting or regeneration errors can degrade ULP bounds. The whole file is disabled under `__OBSOLETE_MATH`.

## Test/Build Signals
Build signals include no struct layout mismatch warnings and successful link of users of `__exp_data`. Runtime tests should exercise `exp`, `exp2`, and `pow` accuracy over ranges that hit many table indices.
