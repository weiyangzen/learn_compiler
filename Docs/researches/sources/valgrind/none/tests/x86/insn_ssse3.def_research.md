# Research: sources/valgrind/none/tests/x86/insn_ssse3.def

## Purpose

`insn_ssse3.def` defines SSSE3 instruction behavior for both MMX and XMM encodings. It covers sign/absolute-value operations, byte alignment, byte shuffle, high-rounding multiply, mixed unsigned/signed multiply-add, and horizontal add/subtract variants.

## Important APIs/Data Structures

The fixture uses typed vector atoms such as `mm.ub`, `mm.sw`, `mm.sd`, `mm.uq`, `xmm.ub`, `xmm.sw`, `xmm.sd`, `xmm.uq`, `m64`, `m128`, and `imm8`. Important mnemonics include `psignb`, `psignw`, `psignd`, `pabsb`, `pabsw`, `pabsd`, `palignr`, `pshufb`, `pmulhrsw`, `pmaddubsw`, `phsubw`, `phsubd`, `phsubsw`, `phaddw`, `phaddd`, and `phaddsw`.

## Control Flow

The file has no runtime control flow. Records are meant to be consumed in order by the generator, with `#` separator lines grouping related MMX, memory, and XMM variants. Each enabled record initializes one source/destination pair and checks the computed vector result.

## Dependencies

It depends on an SSSE3-capable assembler, the instruction-test generator's parser for `#` separators and vector typed atoms, and Valgrind support for SSSE3 opcodes. The test environment must handle both MMX and XMM register files.

## Integration Points

This file integrates with Valgrind/VEX SSSE3 decoding and vector helper semantics. `palignr` is especially broad, covering immediate counts across in-range and out-of-range values for 64-bit and 128-bit forms.

## Risks

Risks include byte order mistakes in `palignr` and `pshufb`, signedness mistakes in `pmaddubsw` and `psign*`, saturation boundary errors in horizontal signed-word operations, and feature-gating failures on hosts without SSSE3.

## Test/Build Signals

Good signals are generated tests that assemble with SSSE3 enabled, reproduce zero-fill behavior for out-of-range `palignr` counts, and match packed results for sign, absolute value, shuffle, multiply, and horizontal arithmetic cases.
