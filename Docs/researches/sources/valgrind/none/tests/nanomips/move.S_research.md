# Research: sources/valgrind/none/tests/nanomips/move.S

## Purpose

`move.S` is a nanoMIPS regression test for comparison, conditional move, paired move, and move-with-branch instructions. It creates deterministic operand combinations from `test_ints` and prints each computed result for harness comparison.

## Important APIs and Data Structures

- `test_ints` contains signed and unsigned edge values: negative small values, zero, positive values, `0x7fffffff`, `0x80000000`, and `0xffffffff`.
- Macros `THREE_REG`, `TWO_REG_1_IMM`, `THREE_REG_A`, `FOUR_REG`, and `MOVE_BALC` abstract the repeated load-operate-print pattern.
- Instruction groups under test are `slt`, `sltu`, `slti`, `sltiu`, `sov`, `movn`, `movz`, `movep`, `movep[rev]`, and `move.balc`.
- Output is emitted by `mwrap_printf` via `lapc[48]` and `jalrc`.

## Control Flow

`main` saves `$ra` and then executes ten linear instruction sections. Each macro loads operands from `test_ints`, executes one target instruction, moves the result and original operands into argument registers, and prints a line. `MOVE_BALC` additionally validates the branch-and-link control transfer by branching to the next local label before printing.

## Dependencies

The test requires nanoMIPS assembler support for the listed instruction encodings and the register aliases used in the macro invocations. It also depends on `mwrap_printf`, libc formatting, and the Valgrind none-tool test harness.

## Integration Points

This file integrates with the nanoMIPS instruction tests and its expected stdout file. It stresses Valgrind/VEX integer comparison semantics, unsigned-versus-signed interpretation, conditional register updates, paired register result placement, zero-register behavior, and direct branch target handling.

## Risks

The macro output reports both result and input operands, so changing register allocation or operand order can produce widespread expected-output churn. Conditional moves are sensitive to the destination's old value, which `THREE_REG_A` deliberately loads before executing `movn`/`movz`. `movep` cases include `$r0`, so incorrect zero-register handling may look like a paired-move bug.

## Test and Build Signals

Success is stdout matching `sources/valgrind/none/tests/nanomips/move.stdout.exp`; the expected file starts with `slt` result lines and continues through all move sections. Build failures point to assembler support gaps for nanoMIPS move-family mnemonics or unresolved `mwrap_printf`. Runtime mismatches identify signedness, conditional update, pair ordering, or branch-link translation regressions.
