# Research: sources/valgrind/none/tests/mips64/branch_and_jump_instructions.c

## Purpose
This file tests pre-r6 MIPS64 branch, branch-and-link, jump, jump-register, and conditional branch instructions with explicit delay-slot control. It validates that Valgrind follows the correct path, executes or skips delay slots as the architecture requires, and preserves return-address behavior for link instructions.

## Important APIs/Data Structures
- `TEST1` checks unconditional `b` with a `nop` delay slot.
- `TEST2` checks `bal` followed by `jr $ra`.
- `TEST2a` and `TEST2b` combine `bal`, indirect jump/register jump, `jal`, and `jalr` forms.
- `TEST3` handles two-register conditional branches such as `beq` and `bne`.
- `TEST4` handles single-register conditional branches such as `bgez`, `bgtz`, `blez`, and `bltz`.
- `TEST5` handles branch-and-link conditionals such as `bgezal` and `bltzal`.
- `reg_val1`, `N`, and `init_reg_val2()` come from `const.h` and provide repeated operand coverage.

## Control Flow
`main` initializes operand values and, only for `__mips_isa_rev < 6`, runs sections for `B`, `BAL`, `BEQ`, `BGEZ`, `BGEZAL`, `BGTZ`, `BLEZ`, `BLTZ`, `BLTZAL`, `BNE`, `JAL/JR`, and `J/JALR`. Each macro emits `.set noreorder` assembly to prevent assembler delay-slot rewriting, manipulates an output register by different increments on taken versus not-taken paths, captures the result, and prints source values with the observed output.

## Dependencies
The file depends on `<stdio.h>`, `const.h`, GCC inline assembly, and legacy MIPS branch instructions that are unavailable or semantically changed on r6. It relies on the assembler honoring `.set noreorder` so the written delay-slot sequences remain intact.

## Integration Points
The source integrates with Valgrind's branch translation and guest program-counter handling. It is listed in `Makefile.am` as `branch_and_jump_instructions` and paired with `branch_and_jump_instructions.vgtest` and `branch_and_jump_instructions.stdout.exp`. Link-register behavior through `$ra` is part of the observable contract.

## Risks
Because all meaningful logic is inside a pre-r6 guard, the test is not useful on r6 builds. Inline labels are macro-generated from instruction/register/value tokens; careless edits can create duplicate labels or invalid assembler symbols. Delay-slot behavior is fragile under assembler reordering, making `.set noreorder` essential.

## Test/Build Signals
A passing run prints named sections and per-instruction output values showing the expected path increments. Mismatches isolate branch-taken decisions, delay-slot execution, or `$ra` writeback. Build failures generally indicate compiling the file with an ISA where legacy branch-and-link forms are not accepted.
