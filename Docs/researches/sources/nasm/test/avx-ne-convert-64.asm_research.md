# Research: sources/nasm/test/avx-ne-convert-64.asm

## Purpose

`avx-ne-convert-64.asm` tests 64-bit encodings for AVX non-EVEX "convert to nearest even" and broadcast conversion instructions. It focuses on BF16/FP16 conversion mnemonics and the late-VEX CPU feature gate.

## Important APIs/Data Structures

- `BITS 64` selects 64-bit addressing with `rax`, `rbx`, and `rcx`.
- Broadcast forms include `vbcstnebf16ps`, `vbcstnebf162ps`, and `vbcstnesh2ps`.
- Conversion forms include `vcvtneebf162ps`, `vcvtneeph2ps`, `vcvtneobf162ps`, `vcvtneoph2ps`, and `vcvtneps2bf16`.
- Explicit memory sizes include `oword` and `yword`.

## Control Flow

The file emits a simple list of conversion instructions. Initial lines use memory broadcast and even/odd BF16/FP16 conversion from memory into `xmm` and `ymm` destinations. After `cpu latevex`, it checks `vcvtneps2bf16` register and memory sources.

## Dependencies

The test depends on NASM's x86 instruction tables for late VEX conversion instructions, vector register classes, 64-bit memory operand parsing, and explicit vector memory-size handling.

## Integration Points

It pairs structurally with the 32-bit `avx-ne-convert.asm` variant, allowing encoder changes to be checked across address-size modes with the same instruction families.

## Risks

Ambiguous memory operands can be mis-sized if `oword`/`yword` inference changes. The `cpu latevex` directive is also important: feature gating regressions could either reject valid late-VEX forms or accept them before the CPU state is enabled.

## Test/Build Signals

The expected signal is clean assembly in 64-bit mode and stable encoded bytes for all listed `vbcstne*` and `vcvtne*` forms. Failures would usually appear as unknown-instruction errors, operand-size mismatches, or address-size encoding diffs.
