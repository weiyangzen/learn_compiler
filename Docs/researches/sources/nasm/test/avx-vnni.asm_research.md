# Research: sources/nasm/test/avx-vnni.asm

## Purpose

`avx-vnni.asm` verifies 32-bit AVX-VNNI base dot-product encodings. It covers byte and word multiply-accumulate forms, including saturating variants, over `xmm` and `ymm` operands.

## Important APIs/Data Structures

- `BITS 32` selects 32-bit addressing and `cpu latevex` enables the instruction family.
- Byte dot-product forms: `vpdpbusd` and `vpdpbusds`.
- Word dot-product forms: `vpdpwssd` and `vpdpwssds`.
- Memory forms use base-only, displacement, and scaled-index 32-bit addresses.

## Control Flow

The file emits a regular matrix: each mnemonic is tested with register-register input and with `[eax]`, `[eax+0x12]`, and `[eax+ebx*2]` memory input for `xmm`, then the same for `ymm`.

## Dependencies

It depends on NASM's AVX-VNNI instruction definitions, late-VEX CPU mode, vector register matching, and 32-bit ModRM/SIB encoding.

## Integration Points

It is paired with `avx-vnni-64.asm` for long-mode coverage and with the INT8/INT16 files for expanded VNNI instruction-family coverage.

## Risks

The saturating and non-saturating variants can be confused in opcode tables. Addressing regressions can also hide until a memory-source form with displacement or index is encoded.

## Test/Build Signals

Successful assembly in 32-bit mode with stable bytes is expected. Regression signals are feature-gate errors, operand-width mismatch diagnostics, or binary diffs in the encoded VNNI cases.
