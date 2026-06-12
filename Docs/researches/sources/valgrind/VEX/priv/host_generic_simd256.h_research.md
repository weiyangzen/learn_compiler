# Research: sources/valgrind/VEX/priv/host_generic_simd256.h

## Purpose

This header declares generic backend helpers for 256-bit SIMD operations. In the listed file set, it exposes a single 256-bit 32-lane permutation helper used when inline instruction selection is not available.

## Important APIs/Data Structures

The declared API is `h_generic_calc_Perm32x8(V256* res, V256* argL, V256* argR)`, annotated with `VEX_REGPARM(3)`. It writes a `V256` result and reads two `V256` operands through pointers.

The only directly referenced data structure is `V256` from `libvex_basictypes.h`.

## Control Flow

The header contains no executable control flow. It uses an include guard, includes VEX basic types, and declares the helper implemented in `host_generic_simd256.c`.

## Dependencies

The header depends on `libvex_basictypes.h` for `V256` and `VEX_REGPARM`. It is paired with `host_generic_simd256.c`.

## Integration Points

Backends include this header to emit generated-code calls to the 256-bit permutation fallback. The calling convention and pointer order form the contract with generated machine code.

The declared helper is the 256-bit analog of the 128-bit `Perm32x4` helper.

## Risks

Because only one helper is declared, callers must not assume this header provides a general 256-bit SIMD fallback library. ABI changes to the declaration would break generated call sequences.

## Test/Build Signals

Build signals include successful compilation and linkage wherever `h_generic_calc_Perm32x8` is referenced. Functional tests should validate selector masking and lane order through generated helper calls.
