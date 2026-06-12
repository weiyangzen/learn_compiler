# Research: sources/valgrind/VEX/priv/host_generic_simd128.h

## Purpose

This header declares generic backend helper functions for 128-bit SIMD arithmetic. These helpers are used when instruction selectors cannot generate inline code for specific vector primops. The comments emphasize that they are backend entities, called from generated code, and should be implemented as straight integer code.

## Important APIs/Data Structures

The header exposes `VEX_REGPARM(3)` helpers taking `V128*` output and input pointers for operations such as `Mul32x4`, signed and unsigned min/max, 64-bit comparisons, arithmetic shifts, narrowing, and `Perm32x4`.

It also declares `h_generic_calc_GetMSBs8x16(ULong w64hi, ULong w64lo)`, marked by comment as not using regparm. This function returns a packed mask of the most significant bits of sixteen bytes represented by two 64-bit halves.

The only data structure referenced directly is `V128`, supplied by `libvex_basictypes.h`.

## Control Flow

The header has no runtime control flow. Its structure is an include guard, a dependency include, and function declarations. One unused-but-tested helper declaration for `PermOrZero8x16` remains commented out, with a note that amd64 generates `PSHUFB` instead.

## Dependencies

The header includes `libvex_basictypes.h` for `V128`, `ULong`, `UInt`, and `VEX_REGPARM`. Implementations are in `host_generic_simd128.c`.

## Integration Points

Backends include this header to emit helper calls for 128-bit SIMD primops. The prototypes are an ABI contract with generated code, so argument order, pointer-based calling style, and regparm annotations are significant.

The declared helper names mirror VEX IR primops, which makes the mapping from instruction selector fallback to helper implementation direct.

## Risks

Changing a declaration can break generated code even if C callers still compile. `GetMSBs8x16` is specifically not declared with `VEX_REGPARM(3)`, unlike the pointer-based helpers, so treating all functions uniformly would be risky.

The header exposes only selected 128-bit operations. A backend must not assume a declaration exists for every IR SIMD primop; many operations may be generated inline instead.

## Test/Build Signals

Build signals include successful linkage of backends that reference these helpers and no calling-convention mismatches. Functional validation should execute generated fallback calls for each declared helper and compare with expected vector semantics.
