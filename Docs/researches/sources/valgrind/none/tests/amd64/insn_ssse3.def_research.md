# Research: sources/valgrind/none/tests/amd64/insn_ssse3.def

## Purpose

This definition file validates SSSE3 instruction semantics in Valgrind's amd64 instruction tests. It covers absolute value, sign manipulation, byte alignment, horizontal add/subtract, multiply-add, rounded multiply, and byte shuffle operations for both MMX and XMM forms.

## Important APIs/Data Structures

The file uses typed instruction rows with MMX (`mm`/`m64`) and XMM (`xmm`/`m128`) operands. Lane suffixes distinguish byte, word, dword, and quadword interpretations. `palignr` uses `imm8[...]` operands and expected packed results to test immediate-controlled byte extraction.

Covered mnemonics include `psignb`, `psignw`, `psignd`, `pabsb`, `pabsw`, `pabsd`, `palignr`, `pshufb`, `phaddw`, `phaddd`, `phaddsw`, `phsubw`, `phsubd`, `phsubsw`, `pmaddubsw`, and `pmulhrsw`.

## Control Flow

There is no executable control flow in this file. Each row is a standalone generated testcase. The `palignr` section systematically sweeps immediate counts for MMX, memory, and XMM forms, including out-of-range counts expected to produce zero.

## Dependencies

The test depends on SSSE3 assembler support and on the instruction-test generator's ability to distinguish MMX and XMM encodings for the same mnemonic. It also relies on correct signedness interpretation for byte and word lanes, especially in mixed signed/unsigned instructions.

## Integration Points

This file plugs into Valgrind's amd64 SIMD instruction regression suite and exercises translator paths added after SSE3. It shares many data types and operand handling paths with the MMX, SSE, and SSE2 definition files but targets SSSE3-specific opcodes and encodings.

## Risks

The most error-prone areas are `palignr` concatenation order and immediate bounds, `pshufb` high-bit zeroing, signed saturation in horizontal operations, and mixed unsigned-byte/signed-word behavior in `pmaddubsw`. A bug in MMX/XMM opcode selection can affect only one operand width while leaving the other apparently correct.

## Test/Build Signals

Passing the generated SSSE3 test with expected stdout is the primary signal. `palignr` failures across a range of immediates can pinpoint off-by-one byte selection, while failures limited to MMX or XMM forms point to encoding or register-class handling.
