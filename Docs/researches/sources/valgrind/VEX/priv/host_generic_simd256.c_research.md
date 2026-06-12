# Research: sources/valgrind/VEX/priv/host_generic_simd256.c

## Purpose

This file implements the generic backend helper currently needed for 256-bit SIMD permutation. It provides a software fallback for `Perm32x8` when an instruction selector cannot emit the operation inline.

## Important APIs/Data Structures

The exported function is `h_generic_calc_Perm32x8(V256* res, V256* argL, V256* argR)`, declared with `VEX_REGPARM(3)` in the paired header. It operates on `V256` union fields, specifically `w32[0]` through `w32[7]`.

There are no local helper structures or scalar helper functions; the implementation is a direct eight-lane assignment.

## Control Flow

The function assigns each result 32-bit lane from `argL` using the corresponding selector lane from `argR`. Each selector is masked with `7`, so only the low three bits choose one of the eight source lanes. The control flow is straight-line with no loops or branches.

## Dependencies

The file includes `libvex_basictypes.h` and `host_generic_simd256.h`. It depends on the VEX `V256` type and the regparm annotation in the declaration path.

## Integration Points

Backends can emit calls to this helper for a 256-bit 32-lane permutation fallback. The helper follows the same pointer-output and pointer-input convention used by other 128/256-bit SIMD helper routines.

It complements `host_generic_simd128.c`, whose `Perm32x4` helper implements the analogous four-lane operation.

## Risks

The key correctness risk is lane-order mismatch. The helper uses `res->w32[i] = argL->w32[argR->w32[i] & 7]`, so the selector vector supplies one index per output lane. If the calling backend expects a different order, the result will be consistently permuted incorrectly.

The helper masks selectors rather than rejecting out-of-range values. That is deliberate for the implemented semantics, but tests need to include selector values above seven.

## Test/Build Signals

Tests should cover identity permutation, reversed lanes, duplicate selectors, and selector values with high bits set to verify `& 7` behavior. Build/link tests should confirm generated-code calls match the `VEX_REGPARM(3)` declaration.
