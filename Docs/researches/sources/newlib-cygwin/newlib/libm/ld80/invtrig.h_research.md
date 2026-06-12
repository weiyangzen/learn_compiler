# Research: sources/newlib-cygwin/newlib/libm/ld80/invtrig.h

## Purpose
Provides thresholds, declarations, name remapping, and inline polynomial evaluators for 80-bit inverse trig functions.

## Important APIs/data structures
Defines `BIAS`, `MANH_SIZE`, `ASIN_LINEAR`, `ACOS_CONST`, `ATAN_CONST`, `ATAN_LINEAR`, and `THRESH`. Optional `STRUCT_DECLS` exposes a packed `LONGDOUBLE` representation. Inline helpers `P`, `Q`, `T_even`, and `T_odd` evaluate polynomial groups.

## Control flow
No top-level runtime flow exists. Inline helpers use Horner evaluation when `STRUCT_DECLS` is not active.

## Dependencies
Depends on `float.h` and `../ld/fpmath.h`.

## Integration points
Shared by ld80 inverse trig source files and paired with `ld80/invtrig.c`.

## Risks
Thresholds are tuned for 64-bit mantissa precision. The optional `STRUCT_DECLS` path changes declaration types and must match users exactly.

## Test/build signals
Compile inverse trig users in both normal and any struct-declaration mode that the build uses. Runtime tests should target small linear regions and range-reduction constants.
