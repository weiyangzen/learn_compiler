# Research: sources/valgrind/none/tests/amd64/insn_pclmulqdq.def

## Purpose

This definition file stress-tests the amd64 `pclmulqdq` carry-less multiplication instruction. It provides many 128-bit XMM and memory operand combinations with expected 128-bit products for different immediate selector values.

## Important APIs/Data Structures

The file uses the same instruction-definition grammar as the other amd64 `.def` files. Every substantive row has the `pclmulqdq` mnemonic, an `imm8[...]` selector, a source operand (`xmm.uq[...]` or `m128.uq[...]`), a destination XMM operand (`xmm.uq[...]`), and an expected two-lane unsigned quadword result.

The important data structure is the pair of 64-bit lanes inside each 128-bit operand. The immediate values `0`, `1`, `16`, and `17` select low/low, high/low, low/high, and high/high lane combinations for carry-less multiplication.

## Control Flow

There is no explicit control flow. The harness runs each row as an independent instruction case. The table alternates register and memory sources and cycles the immediate selectors across many operand values, giving broad coverage of selector decoding and polynomial multiply semantics.

## Dependencies

The test depends on a parser/generator that supports `pclmulqdq`, XMM registers, 128-bit memory operands, unsigned quadword lane formatting, and immediate operands. It also requires an amd64 CPU/toolchain path where PCLMULQDQ can be assembled and either executed natively or emulated by Valgrind.

## Integration Points

This file integrates with the Valgrind amd64 instruction-test framework and validates the decoder/translator implementation for the PCLMULQDQ extension. It complements broader SSE/SSE2 tables by focusing on one instruction with many data points rather than many instructions with a few data points each.

## Risks

The main risks are lane-selection mistakes, operand-order reversal, and treating the operation like integer multiplication rather than carry-less polynomial multiplication. Because all cases use the same mnemonic, parser or assembler support failures would invalidate the whole file. Expected values are dense hexadecimal constants, so manual edits are error-prone.

## Test/Build Signals

Passing output for the generated `insn_pclmulqdq` test is the primary signal. If only one immediate selector class fails, the likely problem is immediate bit decoding; if only memory-source rows fail, the likely issue is memory operand loading or alignment handling.
