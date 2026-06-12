# Research: sources/nasm/test/avx-vnni-int16.asm

## Purpose

`avx-vnni-int16.asm` tests 32-bit AVX-VNNI-INT16 signed and unsigned word dot-product encodings. It mirrors the 64-bit variant while using 32-bit effective addresses.

## Important APIs/Data Structures

- `BITS 32` and `cpu latevex` enable the target instruction set and address mode.
- The tested families are `vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, and `vpdpwuuds`.
- Each family appears in `xmm` and `ymm` widths.
- Memory addressing covers `[eax]`, `[eax+0x12]`, and `[eax+ebx*2]`.

## Control Flow

The file walks the instruction matrix by mnemonic family, emitting register-register and three memory-source forms for each vector width. There are no labels or data sections; the file is purely an encoder fixture.

## Dependencies

It depends on late-VEX feature gating, 32-bit ModRM/SIB address encoding, vector register-class matching, and AVX-VNNI-INT16 opcode definitions.

## Integration Points

Together with `avx-vnni-int16-64.asm`, this file provides address-mode parity coverage for the same signedness and saturation instruction matrix.

## Risks

Because all forms share similar operand shapes, a malformed instruction-table entry could still assemble but encode the wrong opcode or prefix. The scaled-index memory cases are also sensitive to 32-bit SIB byte generation.

## Test/Build Signals

Clean 32-bit assembly with stable bytes is expected. Regressions should surface as unknown mnemonics, vector-width mismatches, CPU-feature rejection, or object/binary byte changes.
