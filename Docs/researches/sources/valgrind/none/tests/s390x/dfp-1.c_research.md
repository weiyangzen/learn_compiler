# Research: sources/valgrind/none/tests/s390x/dfp-1.c

## Purpose
This file tests s390x decimal floating point arithmetic instructions for 64-bit and 128-bit decimal values: add, subtract, multiply, and divide. It prints raw operands, raw result encodings, and condition codes.

## Important APIs/Data Structures
`DFP_BINOP(type, opc, binop, op1, op2, round)` emits an `rrf` instruction with a specific opcode and rounding mode, clears the condition code first, then captures the resulting `cc`. The static `pun_d64` and `pun_d128` constants represent decimal values such as `3.14`, `0.005`, `7`, `22`, and signed variants.

## Control Flow
`main()` prints section headers and invokes `DFP_BINOP` for each instruction/operand combination. The macro executes inline assembly, prints operand bytes, operator text, result bytes, and the final condition code.

## Dependencies
It depends on `dfp_utils.h` and `<stdio.h>`. The test requires s390x DFP instruction support and assembler support for `.insn rrf`.

## Integration Points
The file integrates with Valgrind's DFP instruction regression suite by validating arithmetic result encodings and condition-code classification under translation.

## Risks
The test uses raw opcodes rather than mnemonic names, so opcode mistakes are not self-documenting. Rounding-mode immediates are hard-coded. Output is byte-order-sensitive through `DFP_VAL_PRINT`.

## Test/Build Signals
Success is deterministic output for every arithmetic section. Any incorrect VEX DFP arithmetic or condition-code implementation should produce a stdout mismatch.
