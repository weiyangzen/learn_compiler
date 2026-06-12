# Research: sources/valgrind/VEX/priv/guest_generic_sse.h

## Purpose

This header centralises shared SSE/SSE2/SSE3/SSE4 IR-building helpers used by both x86 and amd64 guest front ends. It avoids duplicated vector-blend and `MPSADBW` IR construction in architecture-specific `toIR.c` files.

## Important APIs/Data Structures

- `math_BLENDPD_128(sV, dV, imm8)` builds a vector select for two packed doubles using an immediate mask.
- `math_BLENDPS_128(sV, dV, imm8)` builds a vector select for four packed singles.
- `math_PBLENDVB_128(vecE, vecG, vec0, gran, opSAR)` builds a variable blend mask by sign-shifting each lane of the control vector.
- `math_PBLENDW_128(sV, dV, imm8)` expands an 8-bit word mask into a V128 mask and blends 16-bit lanes.
- `math_MPSADBW_128(dst_vec, src_vec, imm8)` masks operands, extracts 64-bit halves, calls `g_calc_mpsadbw` for high and low result halves, and recombines them into a V128 temp.

These functions rely on local IR-construction helpers supplied by the including file: `newTemp`, `assign`, `mkV128`, `binop`, `unop`, `mkexpr`, and `vassert`.

## Control Flow

The blend helpers generate masks from immediates or control vectors, compute `source & mask`, compute `dest & ~mask`, OR the two parts, and return an `IRTemp` containing the V128 result.

`math_MPSADBW_128` first applies masks to suppress unneeded bytes and avoid false uninitialised-value reports. It extracts high and low 64-bit halves of both operands, emits two clean calls to `g_calc_mpsadbw` with an immediate/control value selecting low or high calculation, then packs the returned halves with `Iop_64HLtoV128`.

## Dependencies

The header includes `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, and `guest_generic_helpers.h`. It also has an implicit dependency on the including translation unit defining IR-construction macros/functions and maintaining the active `IRSB`.

## Integration Points

x86 and amd64 guest `toIR.c` files include this header after defining their local IR helper macros. Generated clean calls from `math_MPSADBW_128` integrate with `g_calc_mpsadbw` from `guest_generic_helpers.h`. The returned `IRTemp`s are intended to be used directly by instruction decoding cases for the corresponding SSE opcodes.

## Risks

- Include order is part of the contract; including this header before local helper definitions will fail to compile.
- The helpers are `static inline`, so any mismatch between x86 and amd64 local helper semantics can produce different IR for shared logic.
- `math_MPSADBW_128` depends on correct masking to avoid Memcheck false positives and correct immediate decoding to match hardware behaviour.
- The clean call target must remain visible and ABI-compatible in all including translation units.

## Test/Build Signals

Compile x86 and amd64 front ends after any change to confirm required helper macros are in scope. Instruction-level tests should compare `BLENDPD`, `BLENDPS`, `PBLENDVB`, `PBLENDW`, and `MPSADBW` against hardware, including all immediate mask combinations and vector lanes affected by high/low extraction.
