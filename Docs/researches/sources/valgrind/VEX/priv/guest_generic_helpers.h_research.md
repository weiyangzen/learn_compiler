# Research: sources/valgrind/VEX/priv/guest_generic_helpers.h

## Purpose

This header provides small pure-C helper routines shared by x86 and amd64 guest front ends and helper implementations. Its main job is to centralise byte-selection and sum-of-absolute-differences logic used by SSE4 `MPSADBW` handling.

## Important APIs/Data Structures

- `abdU8(xx, yy)` returns the absolute difference between two unsigned bytes.
- `sel8x8_0` through `sel8x8_7` extract a byte from a 64-bit word by fixed lane number.
- `sad_8x4(xx, yy)` computes the sum of absolute differences for the low four bytes of two 64-bit words.
- `g_calc_mpsadbw(sHi, sLo, dHi, dLo, imm_and_return_control_bit)` is marked as a clean helper called from generated code. It computes either the low or high 64-bit half of an `MPSADBW` result.

## Control Flow

`g_calc_mpsadbw` decodes the low three immediate bits and a high control bit indicating whether to calculate the high result half. It selects the relevant 32-bit source chunk from the high or low source word, constructs a 56-bit destination window from the high/low destination words, then computes four adjacent 4-byte SAD results via `sad_8x4`. Those four 16-bit sums are packed into a 64-bit return value.

The smaller selector helpers are straight-line inlines used by `sad_8x4`. `sad_8x4` accumulates four `abdU8` results and returns a 64-bit value for later packing.

## Dependencies

The file depends only on `libvex_basictypes.h` for fixed-width VEX types and conversion helpers such as `toUChar`. It has no IR dependency, which allows it to be included by both IR-building code and runtime helper code.

## Integration Points

`guest_generic_sse.h` emits `mkIRExprCCall` clean calls to `g_calc_mpsadbw` when constructing IR for `MPSADBW`. x86 and amd64 helper files can include the same header to avoid duplicating byte/SAD logic. Since the function is `static inline`, each including translation unit gets its own copy as needed.

## Risks

- Lane numbering and high/low word selection must match the VEX vector layout expected by the SSE front ends; a subtle endian or lane-order mismatch would produce plausible but wrong SIMD results.
- `g_calc_mpsadbw` packs four 16-bit sums into a 64-bit result, so any future change to `sad_8x4` return width or mask assumptions could corrupt packing.
- Because the helper can be called from generated code, it must remain pure, deterministic, and ABI-safe.

## Test/Build Signals

Builds of x86 and amd64 front ends that include `guest_generic_sse.h` should confirm the helper has no missing dependencies. Runtime tests should compare `MPSADBW` translations against hardware for all immediate values, both low and high halves, and source/destination windows crossing the 64-bit boundary.
