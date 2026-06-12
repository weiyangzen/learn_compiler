# Research: sources/musl/src/math/exp_data.h

## Purpose
This header declares the hidden shared data structure for `exp`-family range-reduction tables and polynomial coefficients.

## Important APIs/Data Structures
No callable function is defined; the file provides declarations or constant data. Precision/family: shared-data `exp_data`. static constants and coefficient/table data are central (0 numeric literals detected). Key macros: `_EXP_DATA_H, EXP_TABLE_BITS, EXP_POLY_ORDER, EXP_USE_TOINT_NARROW, EXP2_POLY_ORDER`.

## Control Flow
There is no runtime control flow; compile-time macros define table dimensions and a single hidden object is declared or initialized for consumers.

## Dependencies
Direct includes: `features.h, stdint.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exposes hidden internal symbols for other libm objects

## Risks
Risk is table/header drift: table sizes, hidden symbol names, polynomial orders, and consumers' indexing assumptions must remain exactly synchronized.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run cross-precision conformance checks against the neighboring float/double/long-double implementation. Source size signal: 26 lines, so review depth should match the concentrated numerical surface rather than raw file size.
