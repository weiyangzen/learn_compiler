# Research: sources/nasm/test/avx-ne-convert.asm

## Purpose

`avx-ne-convert.asm` tests 32-bit encodings for AVX non-EVEX nearest-even BF16/FP16 conversion and broadcast instructions. It mirrors the 64-bit variant while using 32-bit base registers.

## Important APIs/Data Structures

- `BITS 32` selects 32-bit addressing with `eax`, `ebx`, and `ecx`.
- Broadcast mnemonics include `vbcstnebf16ps`, `vbcstnebf162ps`, and `vbcstnesh2ps`.
- Conversion mnemonics include even/odd BF16 and FP16 forms plus `vcvtneps2bf16`.
- `oword` and `yword` memory qualifiers pin source sizes for conversion operands.

## Control Flow

The file is a linear instruction list. It first covers memory-only broadcast and conversion forms for `xmm` and `ymm` destinations, then switches to `cpu latevex` and emits `vcvtneps2bf16` register and memory source variants.

## Dependencies

The fixture depends on NASM's late-VEX CPU feature handling, vector operand matcher, 32-bit effective-address encoder, and memory-size inference for BF16/FP16 conversion opcodes.

## Integration Points

It complements `avx-ne-convert-64.asm` and gives the test suite a mode comparison for identical conversion semantics under 32-bit address encoding.

## Risks

The main regression risk is accepting the mnemonic but choosing the wrong memory width or VEX map/prefix. Another risk is feature-gate drift around `cpu latevex`, which should affect only the trailing `vcvtneps2bf16` group.

## Test/Build Signals

Success is clean assembly under `BITS 32` with deterministic bytes. Errors should flag invalid feature gating, unknown conversion mnemonics, or operand mismatch for explicit `oword`/`yword` sources.
