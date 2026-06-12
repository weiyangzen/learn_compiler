# Research: sources/valgrind/none/tests/s390x/vector_integer.c

## Purpose
Exercises a large matrix of s390x vector integer operations: arithmetic, logical, min/max, averages, sign operations, comparisons, count leading/trailing zeros, multiply/sum, shifts/rotates, checksum/Galois-field operations, vector test under mask, add/subtract with carry or borrow, and compare indicators.

## Important APIs/Data Structures
Every instruction is generated with `s390_test_generate()` from `vector.h`. CC-producing forms append `S390_TEST_PUT_CC_TO_RESULT`; special VTM scenarios build masks in vector registers before capturing CC.

## Control Flow
`main()` runs the generated tests in instruction-family order with repeated deterministic random operands. It uses the default print-all behavior unless a generated snippet controls CC through scalar result output.

## Dependencies
Depends on `vector.h` and s390x vector integer facility support. It uses no other local files.

## Integration Points
Provides broad integer-vector regression coverage for Valgrind's s390x decoder, register model, lane arithmetic, and condition-code handling.

## Risks
The file is long and macro-generated, so failures require correlating `insn` labels with generated asm strings. Deterministic random-state ordering means inserting tests changes downstream expected output. Some complex instructions combine carry/borrow state and multiple operands.

## Test/Build Signals
Passing output is stable across runs for the same source and `S390_TEST_COUNT`. Diffs identify the failing instruction label and printed operand/result fields.
