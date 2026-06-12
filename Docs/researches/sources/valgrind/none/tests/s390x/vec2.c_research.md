# Research: sources/valgrind/none/tests/s390x/vec2.c

## Purpose
Uses GCC vector types and raw `.insn` encodings to test additional vector facility operations not expressed through the shared random harness, including shifts, byte-swapped loads/stores, conversions, and mask generation.

## Important APIs/Data Structures
Defines 16-byte vector aliases `ulong_v` and `float_v` plus fixed operand constants. Macro families `TEST_GENERATE` and `TEST_EXEC` create and run instruction groups for single shifts, swapped loads/stores, double shifts, integer/FP conversions, FP/integer conversions, and generate-mask operations.

## Control Flow
`main()` calls each `test_all_*` group. Each group prints a label and formatted vector results for fixed operands, producing deterministic expected output.

## Dependencies
Depends on `<stdio.h>`, GCC vector extensions, and s390x `.insn` encodings for vector opcodes. It does not use `vector.h`.

## Integration Points
Provides independent vector coverage with fixed operands and opcode-level encodings, useful for instructions or formats not covered by the macro harness.

## Risks
Raw opcode strings are harder to audit than mnemonics and can silently test the wrong instruction if constants are wrong. GCC vector layout and printf lane formatting are architecture-sensitive.

## Test/Build Signals
Passing output is deterministic labels plus hexadecimal/float lanes. Build success requires compiler vector support and assembler acceptance of `.insn vrr`/related forms.
