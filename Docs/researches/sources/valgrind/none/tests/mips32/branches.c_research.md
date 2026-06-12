# Research: sources/valgrind/none/tests/mips32/branches.c

## Purpose
This file tests classic MIPS branch, branch-and-link, branch-likely, jump, and jump-register behavior. It uses inline assembly paths that encode taken/not-taken behavior into printed accumulator values.

## Important APIs/Data Structures
- `TESTINST1` and `TESTINST2` test unconditional `b` with and without useful delay-slot work.
- `TESTINST3`, `TESTINST3j`, and `TESTINST3ja` test `bal`, `j`/`jal`/`jr`, and `jalr`/`jr` call-return flows.
- `TESTINST4`, `TESTINST5`, and `TESTINST6` cover two-register, one-register, and link-branch conditional forms.
- `TESTINST4l`, `TESTINST5l`, and `TESTINST6l` cover branch-likely variants.

## Control Flow
`main` prints headings and expands fixed operand tables for each branch family. The macros set source and destination registers, execute the target branch, add different constants on fall-through, delay-slot, branch-target, and return paths, then print the final value. Branch-likely and some link forms are compiled only when `__mips_isa_rev < 6`.

## Dependencies
The file depends on `<stdio.h>`, GCC inline assembly, MIPS branch/jump mnemonics, named general registers, `la`, and `.set noreorder` to preserve delay-slot layout.

## Integration Points
`Makefile.am` builds `branches` and distributes `branches.vgtest`, `branches.stdout.exp`, and `branches.stdout.exp-r6`. The separate R6 fixture reflects removed or changed pre-R6 branch forms.

## Risks
The test is heavily dependent on exact instruction scheduling and delay-slot semantics; compiler or assembler reordering would invalidate it. The macro-generated labels use operand values and instruction names, so accidental duplication can cause assembler label conflicts. Expected outputs encode subtle control-flow behavior and must be updated carefully.

## Test/Build Signals
Passing runs produce exact stdout sections for `b`, conditional branches, branch-likely forms where available, and jump/link flows. Failures indicate branch condition, delay-slot, link-register, or return-address translation regressions.
