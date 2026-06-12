# Research: sources/valgrind/none/tests/s390x/vector_string.c

## Purpose
Tests s390x vector string/search instructions, including find-any-element, find-element-equal/not-equal with zero variants, string range compare, and targeted edge cases for `vfenezbs` condition codes.

## Important APIs/Data Structures
Uses `s390_test_generate()` for `vfae*`, `vfee*`, `vfene*`, and `vstrc*` variants across byte, halfword, and word element sizes and all relevant immediate controls. CC-producing variants append `S390_TEST_PUT_CC_TO_RESULT`.

## Control Flow
`main()` sequentially invokes all generated variants with deterministic random operands, then runs explicit `vfenezbs0`..`vfenezbs3` edge cases that load known bytes before executing the instruction.

## Dependencies
Depends on `vector.h` and s390x vector string instruction assembler support. No additional local helpers are included.

## Integration Points
Complements integer/float vector tests by covering string-oriented vector opcodes and their immediate-control bits in Valgrind's s390x backend.

## Risks
Some generated labels intentionally differ only by immediate value, so expected-output maintenance is verbose. A few asm strings appear copy-like across byte/halfword/word variants, making typo regressions possible. Random operands can obscure edge-case intent except for the final explicit cases.

## Test/Build Signals
Passing output is a stable list of instruction blocks with selected result/CC fields. Failures indicate element-width, zero-termination, range, or CC semantics problems.
