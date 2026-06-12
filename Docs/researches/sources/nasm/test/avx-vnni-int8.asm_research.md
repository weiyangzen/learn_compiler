# Research: sources/nasm/test/avx-vnni-int8.asm

## Purpose

`avx-vnni-int8.asm` tests 32-bit AVX-VNNI-INT8 dot-product encodings for signed/unsigned and saturating byte combinations. It uses 32-bit addressing forms while covering both `xmm` and `ymm` vectors.

## Important APIs/Data Structures

- `BITS 32` and `cpu latevex` are the key mode and feature directives.
- Mnemonic families include `vpdpbsud`, `vpdpbsuds`, `vpdpbssd`, `vpdpbssds`, `vpdpbuud`, and `vpdpbuuds`.
- Memory operands use `[eax]`, `[eax+0x12]`, and `[eax+ebx*2]`.
- Register operands use low `xmm`/`ymm` registers to focus on 32-bit memory encoding.

## Control Flow

For every mnemonic family, the file emits one register-register case followed by base-only, displacement, and scaled-index memory cases for `xmm`, then repeats the pattern for `ymm`.

## Dependencies

The test depends on NASM's late-VEX feature gate, AVX-VNNI-INT8 opcode table entries, vector-width operand matching, and 32-bit effective-address encoding.

## Integration Points

This is the 32-bit counterpart to `avx-vnni-int8-64.asm` and fits into the VNNI test cluster covering base, INT8, and INT16 dot-product instruction families.

## Risks

Small mnemonic differences encode different signedness and saturation semantics, so table transposition bugs can be hard to spot without byte comparison. Memory forms also depend on correct SIB generation for `[eax+ebx*2]`.

## Test/Build Signals

Expected signals are clean assembly and deterministic bytes for every INT8 VNNI form. Failures include operand mismatch diagnostics, unknown instructions, or changed binary output.
