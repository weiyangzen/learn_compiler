# Research: sources/nasm/test/avx-vnni-64.asm

## Purpose

`avx-vnni-64.asm` verifies 64-bit AVX-VNNI dot-product encodings for byte and word multiply-accumulate instructions. It checks register-register and memory-source forms across `xmm` and `ymm` widths.

## Important APIs/Data Structures

- `BITS 64` and `cpu latevex` enable 64-bit late-VEX AVX-VNNI syntax.
- Tested byte dot-product mnemonics: `vpdpbusd` and `vpdpbusds`.
- Tested word dot-product mnemonics: `vpdpwssd` and `vpdpwssds`.
- Memory operands cover `[rax]`, displacement `[rax+0x12]`, and indexed `[rax+rbx*2]`.

## Control Flow

The fixture emits each mnemonic in `xmm` and `ymm` forms. For each width it starts with a register source and then covers base-only, base-plus-displacement, and base-plus-index memory addressing.

## Dependencies

It depends on NASM late-VEX feature gating, AVX-VNNI instruction definitions, 64-bit ModRM/SIB encoding, and vector register class selection.

## Integration Points

This is the 64-bit counterpart to `avx-vnni.asm`. Together they validate that the same VNNI instruction table entries work under both 32-bit and 64-bit effective-address rules.

## Risks

The indexed memory forms can expose SIB encoding bugs, while the saturating `*s` variants can be confused with non-saturating opcode forms. Feature-gate changes around `cpu latevex` may reject otherwise valid instructions.

## Test/Build Signals

Successful assembly in 64-bit mode with stable bytes is the primary signal. Any unknown mnemonic, wrong register-width match, or memory-address encoding drift indicates a regression.
