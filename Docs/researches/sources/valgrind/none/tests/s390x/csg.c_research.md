# Research: sources/valgrind/none/tests/s390x/csg.c

## Purpose
This file is the 64-bit companion to `cs.c`, testing s390x `csg` compare-and-swap on doubleword operands. It validates condition-code and operand update behavior for matching and non-matching memory contents.

## Important APIs/Data Structures
`test(int64_t op1_init, int64_t op2_init, int64_t op3_init, int expected_cc)` fixes operand registers 8 and 9, uses a stack `int64_t op2` as the memory operand, and captures the condition code after `csg`.

## Control Flow
`main()` invokes `test()` twice. On success, `csg` should replace operand 2 with operand 3 and report `cc = 0`. On failure, it should copy operand 2 into operand 1 and report `cc = 1`. The helper prints all before/after states and emits error messages if either invariant is violated.

## Dependencies
The file includes `<stdint.h>`, `<stdio.h>`, and `<string.h>`, with the last unused. It requires s390x inline assembly support and 64-bit general register operands.

## Integration Points
It integrates with the s390x regression suite as a direct check of Valgrind/VEX `csg` translation for memory update, register update, and condition-code state.

## Risks
The test does not validate concurrency or memory ordering, only single-thread architectural results. Output formatting uses `%#lx`, assuming `long` is 64 bits on the s390x target.

## Test/Build Signals
The relevant runtime signal is two complete before/after traces with expected `cc` values and no "condition code is incorrect" or operand update diagnostics.
