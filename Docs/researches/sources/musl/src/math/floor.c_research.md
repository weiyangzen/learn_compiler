# Research: sources/musl/src/math/floor.c

## Purpose
This double-precision source implements downward integer rounding for the active floating-point type while preserving special values.

## Important APIs/Data Structures
Functions/symbols: `floor`. Precision/family: double-precision `floor`. static constants and coefficient/table data are central (3 numeric literals detected). Key macros: `EPS, EPS`.

## Control Flow
The function classifies exponent bits, returns already-integral or zero inputs unchanged, uses a large `toint` add/subtract sequence to form an integer neighbor, then adjusts by one when the chosen rounding direction requires it.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: floor, FORCE_EVAL.

## Integration Points
exports or defines `floor`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
Rounding-mode sensitivity, inexact/invalid exception behavior, signed-zero preservation, and overflow at conversion boundaries are the main regression risks.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run tests under all supported rounding modes and with floating-point exceptions observable. Source size signal: 31 lines, so review depth should match the concentrated numerical surface rather than raw file size.
