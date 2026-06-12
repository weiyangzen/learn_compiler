# Research: sources/musl/src/math/exp2l.c

## Purpose
This long-double source implements the base-2 exponential using shared exponential table data and polynomial reconstruction.

## Important APIs/Data Structures
Functions/symbols: `exp2l`. Precision/family: long-double `exp2`. static constants and coefficient/table data are central (560 numeric literals detected). Key macros: `TBLBITS, TBLSIZE, TBLBITS, TBLSIZE`.

## Control Flow
The function screens tiny and huge inputs, reduces the argument to an integer table index plus small residual, reconstructs a scale from table bits, evaluates a polynomial, and diverts overflow or subnormal cases through a special-case helper.

## Dependencies
Direct includes: `libm.h`. Internal/helper references observed: exp2, scalbnl, FORCE_EVAL.

## Integration Points
exports or defines `exp2l`; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 619 lines, so review depth should match the concentrated numerical surface rather than raw file size.
