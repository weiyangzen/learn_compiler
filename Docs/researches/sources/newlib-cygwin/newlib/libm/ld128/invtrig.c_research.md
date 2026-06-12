# Research: sources/newlib-cygwin/newlib/libm/ld128/invtrig.c

## Purpose
Stores shared 113-bit long-double constants for inverse trigonometric functions.

## Important APIs/Data Structures
Defines polynomial coefficients `pS*`/`qS*` for asin/acos, `atanhi[]`, `atanlo[]`, `aT[]` for atan reduction/evaluation, and `pi_lo`.

## Control Flow
This file has no executable control flow beyond constant definitions.

## Dependencies
Includes `invtrig.h`, which renames exported constant symbols with `_ItL_` prefixes and declares the tables.

## Integration Points
Shared by ld128 inverse trig implementations that include `invtrig.h` and call its inline polynomial helpers.

## Risks
Coefficient order and precision must match the inline evaluators in `invtrig.h`. Accidentally changing symbol names would break users compiled with the macro-renamed declarations.

## Test/Build Signals
Build should produce the `_ItL_*` constant symbols exactly once. Runtime tests belong to asinl, acosl, and atanl consumers, especially near reduction thresholds.
