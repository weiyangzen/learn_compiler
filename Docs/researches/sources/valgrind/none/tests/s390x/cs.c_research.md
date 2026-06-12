# Research: sources/valgrind/none/tests/s390x/cs.c

## Purpose
This file tests the 32-bit s390x `cs` compare-and-swap instruction. It verifies both success and failure cases, including the condition code and the architectural side effect on the first or second operand.

## Important APIs/Data Structures
`test(int32_t op1_init, int32_t op2_init, int32_t op3_init, int expected_cc)` is the single test helper. It fixes operand registers 8 and 9, uses a local `int32_t op2` memory operand, and captures `cc` with `ipm`/`srl`.

## Control Flow
`main()` runs two cases: one where operand 1 equals memory and `cs` stores operand 3 into memory, and one where comparison fails and memory is loaded back into operand 1. `test()` prints before/after values, prints `cc`, and emits diagnostic text if the observed update does not match `expected_cc`.

## Dependencies
It depends on `<stdint.h>`, `<stdio.h>`, and `<string.h>`, though string routines are not used. It requires s390x inline assembly and GCC constraints for memory (`Q`) and data registers (`d`).

## Integration Points
The file is a focused regression for Valgrind's emulation of atomic compare-and-swap register/memory effects and condition-code reporting.

## Risks
The memory operand is a stack local, so compiler constraints must preserve addressability. The test is not multithreaded; it validates instruction semantics, not atomic inter-thread behavior.

## Test/Build Signals
Expected output shows `cc = 0` and memory updated in the first case, then `cc = 1` and operand 1 updated from memory in the second case, with no diagnostic error lines.
