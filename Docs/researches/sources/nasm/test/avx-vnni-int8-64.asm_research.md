# Research: sources/nasm/test/avx-vnni-int8-64.asm

## Purpose

`avx-vnni-int8-64.asm` verifies 64-bit AVX-VNNI-INT8 dot-product encodings. It covers signed/unsigned byte combinations and saturating variants for `xmm` and `ymm` destinations.

## Important APIs/Data Structures

- `BITS 64` and `cpu latevex` select long mode and the late-VEX feature set.
- Tested mnemonic families: `vpdpbsud`, `vpdpbsuds`, `vpdpbssd`, `vpdpbssds`, `vpdpbuud`, and `vpdpbuuds`.
- High vector registers `xmm14` and `ymm14` are included.
- Some memory operands use explicit `oword` and `yword` size qualifiers.

## Control Flow

The file iterates over each INT8 dot-product family, first emitting a register-register instruction, then base, displacement, and indexed memory-source forms. Both `xmm` and `ymm` widths are covered for every family.

## Dependencies

It depends on AVX-VNNI-INT8 instruction-table support, late-VEX CPU gating, 64-bit address encoding, high-register prefix fields, and memory-size inference for vector operands.

## Integration Points

It complements `avx-vnni-int8.asm` and extends the base VNNI fixtures with the broader signedness matrix introduced by INT8 dot-product instructions.

## Risks

The explicit `oword`/`yword` cases can reveal memory-size inference regressions. High-register operands and saturation suffixes also increase the chance of subtle prefix or opcode selection errors.

## Test/Build Signals

The success signal is clean 64-bit assembly and stable output bytes. Errors should identify missing instruction definitions, rejected late-VEX feature state, or incorrect operand-size matching.
