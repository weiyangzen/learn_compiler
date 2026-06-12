# Research: sources/valgrind/none/tests/mips64/branch_pc.c

## Purpose
This file tests MIPS64 r6 floating-point branch-on-zero/nonzero instructions `bc1eqz` and `bc1nez`, with attention to program-counter flow through nested branch labels. It verifies Valgrind's handling of FPU-register condition interpretation and branch target sequencing.

## Important APIs/Data Structures
- `u_double` is a union with a `double` view and a `long long bits[10]` view, used to seed raw floating-point bit patterns.
- `condition[]` stores raw condition data loaded into FPU registers for branch tests.
- `a[]` stores double values loaded as the alternate FPU operands.
- `TEST(instruction, LID, FD, FS, FDval, condition)` emits a two-branch control-flow pattern using the selected FPU registers and records an integer path sum in `$v0`.

## Control Flow
`main` is guarded by `#if (__mips_isa_rev>=6)`. It prints `bc1eqz`, runs `TEST` over a range of FPU register/value combinations, then prints `bc1nez` and repeats the same matrix. Inside `TEST`, assembly loads two FPU registers, clears `$v0`, executes the first branch to one label, conditionally accumulates constants on fallthrough paths, executes a second branch to another label, and finally prints the resulting path sum.

## Dependencies
The file depends on `<stdio.h>`, MIPS64 r6 FPU branch instructions, GCC inline assembly, and the `__mips_isa_rev` compiler macro. The assembler must support `l.d`, `bc1eqz`, and `bc1nez`.

## Integration Points
This test is registered as `branch_pc` in the MIPS64 makefile and distributed with `branch_pc.vgtest` and `branch_pc.stdout.exp`. It directly exercises Valgrind's r6 FPU branch decoder, target-PC calculation, and control-flow stitching across multiple labels in one assembly block.

## Risks
The `condition` and `a` arrays are indexed beyond their visible initializer counts in the macro invocations, so the test relies on static zero-initialization and adjacent object layout assumptions being benign for these cases. It is r6-only; non-r6 builds intentionally produce no branch test output. Any assembler scheduling that changed the `.set noreorder` sequence would invalidate the path sums.

## Test/Build Signals
Passing output consists of `bc1eqz` and `bc1nez` sections with deterministic `result` hex values. Failures indicate wrong zero/nonzero interpretation of FPU register contents, wrong branch target selection, or incorrect PC advancement through the assembly labels. Build failures indicate missing r6 FPU branch support.
