# Research: sources/valgrind/none/tests/s390x/vec3.c

## Purpose
Tests another collection of vector operations with fixed constants and raw instruction encodings, including evaluate, gather element, one-, two-, and three-operand vector operations, and vector-enhanced compare forms.

## Important APIs/Data Structures
Defines `ulong_v` and `float_v` vector types and fixed constants `v0`, `v8`, `va`..`vf`. Macro families `TEST_VEVAL`, `TEST_VGEM`, `TEST_V1OP`, `TEST_V2OP`, `TEST_V2OPC`, `TEST_V3OP`, and `TEST_VEC` emit and print instruction results.

## Control Flow
`main()` calls grouped `test_all_*` functions. Each group iterates a hard-coded list of opcode/immediate combinations and prints formatted vector outputs.

## Dependencies
Depends on `<stdio.h>`, GCC vector extensions, and s390x raw vector `.insn` formats. It is independent of `vector.h`.

## Integration Points
Broadens vector instruction regression coverage with fixed operands, making it easier to compare output across Valgrind changes for newer or less-common vector opcodes.

## Risks
The heavy macro/raw-opcode style is difficult to audit. Because tests print outputs rather than assert internally, expected-output files carry the oracle. Compiler vector lane order must match the target ABI.

## Test/Build Signals
Passing output is deterministic labels and lane values. Build failures point to unsupported vector instruction encodings; runtime diffs identify decoding or execution errors.
