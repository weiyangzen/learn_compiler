# Research: sources/valgrind/none/tests/s390x/misc3.c

## Purpose
`misc3.c` tests miscellaneous-instruction-extension 3 operations: ternary logical instructions, select instructions, and `MVCRL`.

## Important APIs/Data Structures
Macro families generate `test_<insn>` functions for logical opcodes and select opcodes using `.insn rrf`. `test_mvcrl` wraps the `.insn sse` encoding for move right-to-left.

## Control Flow
`main` runs all logical tests, then select tests, then a series of overlapping and non-overlapping `MVCRL` copies into a buffer and prints 64-byte chunks.

## Dependencies
It uses standard I/O and s390x `.insn` assembler encodings. No local headers are needed.

## Integration Points
This standalone test broadens none-tool coverage for newer miscellaneous instructions not necessarily accepted by older assembler mnemonics.

## Risks
Manual opcode constants must match the intended instructions. Overlap copy cases are sensitive to exact MVCRL direction and length-minus-one semantics.

## Test/Build Signals
Successful output lists each mnemonic and deterministic input/output rows, followed by an `mvcrl` buffer dump.
