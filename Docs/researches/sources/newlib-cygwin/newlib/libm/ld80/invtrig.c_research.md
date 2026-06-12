# Research: sources/newlib-cygwin/newlib/libm/ld80/invtrig.c

## Purpose
Stores shared 80-bit constants for inverse trigonometric functions.

## Important APIs/data structures
Defines `pS0...pS6`, `qS1...qS5`, `atanhi[]`, `atanlo[]`, `aT[]`, and `pi_lo`, with names remapped by `invtrig.h` to `_ItL_*` symbols.

## Control flow
There is no runtime control flow. This is a constant-definition translation unit.

## Dependencies
Includes `invtrig.h`, which supplies declarations and macro remapping.

## Integration points
Provides coefficient storage for `asinl`, `acosl`, and `atanl` implementations that include `ld80/invtrig.h`.

## Risks
The polynomial degrees are lower than ld128 and must match the ld80 header helper functions. Wrong linkage mode with `STRUCT_DECLS` would cause type mismatches.

## Test/build signals
Build should link exactly one copy of these constants. Accuracy tests should cover inverse trig small-value and endpoint regions.
