# Research: sources/nasm/test/avx512er.asm

## Purpose

`avx512er.asm` is an AVX-512 Exponential and Reciprocal encoding corpus converted from GAS. It checks EVEX encodings for approximate exponential, reciprocal, and reciprocal-square-root instructions across packed and scalar forms.

## Important APIs/Data Structures

- `%macro testcase 2` supports dual source/byte generation using `SRC` and `BIN`.
- `bits 64` enables long-mode AVX-512 syntax.
- Instruction families include `vexp2ps/pd`, `vrcp28ps/pd/ss/sd`, and `vrsqrt28ps/pd/ss/sd`.
- Modifiers and operands include `{k7}`, `{z}`, `{sae}`, `zmm30`, `xmm30`, memory broadcasts, and compressed displacement edge cases.

## Control Flow

The file emits one `testcase` per encoding. Packed forms cover unmasked register sources, SAE, full-vector memory, broadcast memory, and displacement boundaries. Scalar forms cover three-register operands, masked and zeroing variants, SAE, and memory sources.

## Dependencies

It depends on NASM's AVX-512ER instruction definitions, EVEX prefix generation, opmask and zeroing semantics, SAE parsing, broadcast matching, and 64-bit ModRM/SIB plus compressed displacement encoding.

## Integration Points

Like the AVX-512CD corpus, this file integrates with a source-versus-byte test harness and preserves converted GAS reference cases. It is a regression guard for EVEX modifier and displacement handling.

## Risks

SAE is only valid on specific forms, so over-permissive operand matching can accept invalid instructions. Packed and scalar forms also differ in operand counts and masking behavior, making table-entry reuse risky.

## Test/Build Signals

Successful assembly should produce bytes matching the paired literals for all `testcase` entries. Failures are most informative when they identify EVEX prefix-byte differences, invalid SAE handling, or compressed displacement boundary mismatches.
