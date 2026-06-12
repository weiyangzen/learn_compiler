# Research: sources/valgrind/none/tests/s390x/laa.c

## Purpose
`laa.c` tests Load and Add (`LAA`) condition-code and memory update behavior.

## Important APIs/Data Structures
The central helper is `test(int32_t op1_init, int32_t op2_init, int32_t op3_init, int expected_cc)`, using fixed registers 8 and 9 for operands and a stack variable for memory.

## Control Flow
`test` prints initial operands, executes the interlocked add instruction, captures condition code, and checks the resulting condition against expected sign/zero rules. `main` supplies cases for zero, negative, positive, and overflow-like outcomes.

## Dependencies
It uses standard integer/string headers and s390x inline assembly for the LAA instruction.

## Integration Points
The test is a standalone regression for interlocked-access facility behavior under Valgrind.

## Risks
The correctness checks are mostly condition-code focused; the comment explicitly leaves a full cc=3 result check incomplete. Fixed register bindings must match the encoded instruction operands.

## Test/Build Signals
Successful output has no `condition code is incorrect` or sign/result mismatch messages. Build requires LAA assembler support.
