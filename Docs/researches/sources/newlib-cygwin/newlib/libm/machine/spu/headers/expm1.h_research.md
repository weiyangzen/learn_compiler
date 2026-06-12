# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/expm1.h

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/spu/headers/expm1.h` is a scalar SPU math wrapper for `_expm1`. It adapts the public scalar-style helper to the vector implementation in `expm1d2.h` and returns the preferred scalar lane.

## Important APIs/Data Structures

- Public inline: `double _expm1(double x)`.
- Includes `headers/expm1d2.h`.
- Uses `spu_promote` to place scalar arguments in vector lane 0 and `spu_extract` to recover lane 0 from `_expm1d2(...)`.

## Control Flow

The function performs no approximation itself. It promotes the scalar input, calls the vector routine, and extracts element 0 as the scalar result.

## Dependencies

The wrapper depends on the included vector header for the implementation and on SPU intrinsics made available through that dependency. It has no independent constants or state.

## Integration Points

This header is the scalar entry point used by SPU libm include glue when callers request the underscored helper corresponding to the C99 math function.

## Risks

All numerical behavior, special cases, and performance come from the vector implementation. Any mismatch in lane promotion/extraction would affect only scalar calls while vector callers remain unaffected.

## Test/Build Signals

Build validation is mainly compile coverage under an SPU configuration where `expm1d2.h` is reachable. Runtime checks should compare `_expm1` with the corresponding libm function for representative scalar inputs and edge cases handled by the vector kernel.
