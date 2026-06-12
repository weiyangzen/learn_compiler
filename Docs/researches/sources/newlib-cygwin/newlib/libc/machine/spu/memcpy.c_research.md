# Research: sources/newlib-cygwin/newlib/libc/machine/spu/memcpy.c

## Purpose
Implements the SPU local-store `memcpy` routine, optimized for SPU vector/scalar memory behavior while matching the standard libc contract.

## Important APIs/Data Structures
Defines function(s) `memcpy`. Includes `spu_intrinsics.h`, `stddef.h`, `vec_literal.h`, `../../string/local.h`. Notable helper calls/macros include `memcpy`, `spu_extract`, `spu_cmpgt`, `spu_promote`, `spu_add`, `spu_splats`, `VEC_LITERAL`, `spu_shuffle`, `spu_rlmaskqwbyte`, `spu_slqwbyte`, `spu_sel`, `spu_and`, `spu_or`.

## Control Flow
The function handles trivial sizes, aligns or chunks local pointers as needed, performs the byte/word/vector operation, and returns the standard result value.

## Dependencies
Depends on SPU compiler intrinsics or local C helpers and the standard libc prototype for the memory routine.

## Integration Points
Overrides or supplements the generic newlib implementation for SPU local-store calls to `memcpy`.

## Risks
Risks include overlap semantics for memmove, signedness of comparison bytes, alignment assumptions, and compiler transforming loops into calls back to the same routine.

## Test/Build Signals
Build signals are successful SPU compilation without recursive libcalls. Runtime signals are standard libc memory tests over alignment, size, overlap, and byte-value cases.
