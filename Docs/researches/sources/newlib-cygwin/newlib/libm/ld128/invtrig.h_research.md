# Research: sources/newlib-cygwin/newlib/libm/ld128/invtrig.h

## Purpose
Provides shared thresholds, declarations, macro-renamed constants, and inline polynomial evaluators for ld128 inverse trigonometric functions.

## Important APIs/Data Structures
Defines `BIAS`, `MANH_SIZE`, `ASIN_LINEAR`, `ACOS_CONST`, `ATAN_CONST`, `ATAN_LINEAR`, `THRESH`, `pio2_hi`, `pio2_lo`, and `pio4_hi`. Inline helpers `P()`, `Q()`, `T_even()`, and `T_odd()` evaluate rational and atan polynomial pieces.

## Control Flow
The inline helpers evaluate fixed Horner forms. The threshold macros guide consumers' range-specific branches but no public function is defined here.

## Dependencies
Includes `<float.h>` and `../ld/fpmath.h`; expects constant definitions from `invtrig.c`.

## Integration Points
Used by asinl, acosl, and atanl implementations to share ld128 constants and approximation code without duplicating tables.

## Risks
The `THRESH` and exponent constants are tied to the 113-bit representation. Macro renaming means local symbol naming must stay synchronized with `invtrig.c`.

## Test/Build Signals
Compile consumers should resolve `_ItL_*` symbols. Functional tests should stress asin/acos near `0`, `0.95`, and `1`, and atan near tiny and huge thresholds.
