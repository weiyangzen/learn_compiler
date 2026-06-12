# Research: sources/valgrind/VEX/priv/host_generic_simd128.c

## Purpose

This file implements generic backend helpers for 128-bit SIMD operations that instruction selectors cannot or do not want to emit inline. The helpers implement named IR primops but are backend helper routines rather than clean IR-visible helper calls. The comments require them to be safe for generated-code calls and to avoid floating-point or MMX instructions.

## Important APIs/Data Structures

The externally visible functions operate mostly on `V128*` output and input pointers, with `VEX_REGPARM(3)` calling convention. Implemented operations include 32-bit lane multiplication, signed and unsigned min/max, unsigned 16-bit min/max, signed 8-bit min/max, 64-bit equality and signed greater-than comparisons, arithmetic right shifts, saturating and truncating narrowing, 32-bit lane permutation, and extraction of byte most-significant bits.

The file uses the `V128` union fields `w8`, `w16`, `w32`, and `w64`. Local scalar helpers such as `mul32`, `max32S`, `min32U`, `cmpEQ64`, `sar8`, `qnarrow32Sto16U`, and `narrow32to16` encapsulate per-lane behavior.

## Control Flow

Most helpers are straight-line lane-wise assignments. For example, `h_generic_calc_Mul32x4` multiplies four 32-bit lanes, while min/max helpers select lane results independently. Comparison helpers produce all-ones lanes for true and zero for false.

Shift helpers mask the shift count (`& 63` for 64-bit lanes, `& 7` for 8-bit lanes) before performing scalar shifts. Comments state that out-of-range shifts are semantically invalid for these primops, but masking avoids undefined C shifts.

Narrowing helpers concatenate lanes from the right argument into lower result lanes and lanes from the left argument into upper result lanes, matching the corresponding binary narrowing primops. `h_generic_calc_Perm32x4` uses each selector lane masked with `3` to index a source 32-bit lane. `h_generic_calc_GetMSBs8x16` uses bit-twiddling over two `ULong` halves to pack sixteen byte sign bits into a `UInt`.

## Dependencies

This file includes `libvex_basictypes.h` and `host_generic_simd128.h`. It depends on VEX vector type `V128`, integer types, conversion helpers such as `toUInt`, `toUShort`, and `toUChar`, and the `VEX_REGPARM` ABI macro from the header path.

## Integration Points

Backends include the header and emit calls to these helpers when inline host SIMD code is unavailable. The function names align with IR primop names, so they serve as software implementations of specific vector semantics. `GetMSBs8x16` is explicitly not regparm, which matters for generated call sequences.

These helpers complement the 64-bit and 256-bit SIMD helper files and share a lane-by-lane implementation style.

## Risks

The main risks are lane order and signedness mistakes. Narrowing helpers use a specific argument ordering (`argR` first into lower lanes, `argL` second into upper lanes), and changing that would silently break primop semantics. Signed comparisons and arithmetic shifts rely on casts through signed C types.

Masking out-of-range shift counts prevents undefined behavior but can hide upstream selector bugs; comments indicate such counts should not occur. Helper-call ABI must remain consistent with generated code.

## Test/Build Signals

Tests should compare each helper against expected lane-wise results, including signed min/max boundaries, comparison all-ones masks, saturating narrow limits, truncating narrow wrap behavior, permutation selector masking, arithmetic shifts of negative values, and `GetMSBs8x16` packing order. Build tests should confirm generated-code call conventions match the header declarations.
