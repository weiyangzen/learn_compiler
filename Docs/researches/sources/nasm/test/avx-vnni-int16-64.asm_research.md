# Research: sources/nasm/test/avx-vnni-int16-64.asm

## Purpose

`avx-vnni-int16-64.asm` tests 64-bit AVX-VNNI-INT16 dot-product encodings. It focuses on signed/unsigned word combinations and saturating variants across `xmm` and `ymm` operands.

## Important APIs/Data Structures

- `BITS 64` and `cpu latevex` select 64-bit late-VEX AVX-VNNI-INT16 support.
- Tested mnemonic families: `vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, and `vpdpwuuds`.
- Operands use `xmm`/`ymm` registers, including high-numbered `xmm14`/`ymm14`.
- Memory forms include base, displacement, and scaled-index addressing.

## Control Flow

For each signedness/saturation family, the file emits one register-register form and three memory-source forms for both vector widths. Several cases deliberately use register 14 to exercise extended register encoding in VEX fields.

## Dependencies

The fixture depends on NASM's late-VEX CPU state, AVX-VNNI-INT16 instruction definitions, vector width matching, REX/VEX high-register encoding, and 64-bit SIB addressing.

## Integration Points

It pairs with `avx-vnni-int16.asm` for 32-bit coverage and sits beside the base VNNI and INT8 fixtures as a signedness matrix for dot-product instruction support.

## Risks

The mnemonics differ by only a few letters, so table-entry swaps between signed/unsigned or saturating/non-saturating forms are plausible. High register numbers and indexed addressing add prefix-bit regression risk.

## Test/Build Signals

Success is clean assembly with deterministic encodings for all INT16 dot-product combinations. Failures commonly show as operand match errors, invalid late-VEX feature handling, or byte diffs around high-register operands.
