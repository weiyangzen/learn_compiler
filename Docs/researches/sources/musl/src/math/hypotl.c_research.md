# Research: sources/musl/src/math/hypotl.c

## Purpose
This long-double source implements overflow/underflow-resistant Euclidean norm.

## Important APIs/Data Structures
Functions/symbols: `hypotl, sq`. Precision/family: long-double `hypot`. preprocessor constants describe table sizes, polynomial orders, or ABI aliases. Key macros: `SPLIT, SPLIT`.

## Control Flow
The implementation first classifies exceptional inputs, chooses a numerically stable range or argument reduction path, evaluates internal kernels or polynomial/table approximations, and uses scaling to avoid overflow or cancellation.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: primarily local arithmetic, bit operations, and the exported entry point.

## Integration Points
exports or defines `hypotl, sq`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 66 lines, so review depth should match the concentrated numerical surface rather than raw file size.
