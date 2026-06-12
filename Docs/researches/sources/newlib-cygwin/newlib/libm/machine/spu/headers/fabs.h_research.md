# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fabs.h

## Purpose

`fabs.h` implements scalar double `_fabs` by clearing the sign bit with SPU vector integer operations.

## Important APIs/Data Structures

- Public inline: `double _fabs(double x)`.
- Uses `vec_ullong2`, `spu_promote`, `spu_andc`, and `VEC_SPLAT_U64(0x8000000000000000ULL)`.

## Control Flow

The input is promoted to a vector, the sign bit is cleared, and lane 0 is extracted as a double.

## Dependencies

It includes `<spu_intrinsics.h>` and `headers/vec_literal.h` for vector literal macros.

## Integration Points

This is the scalar double absolute-value helper for SPU libm headers.

## Risks

It operates at the bit level and does not inspect NaNs, infinities, or exceptions. Correctness depends on IEEE double sign-bit layout.

## Test/Build Signals

Build tests should compile the vector literal macros. Runtime tests should cover positive, negative, signed zero, infinities, and NaN payload preservation except for the sign bit.
