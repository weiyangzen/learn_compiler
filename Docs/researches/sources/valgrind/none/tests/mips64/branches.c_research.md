# Research: sources/valgrind/none/tests/mips64/branches.c

## Purpose
This source is a broad MIPS64 branch and jump regression test for Valgrind. It covers unconditional branches, delay-slot execution, conditional branch decisions, branch-likely forms on pre-r6 targets, and absolute/indirect jump-and-link sequences.

## Important APIs/Data Structures
- `TESTINST1`, `TESTINST2`, and `TESTINST3` test unconditional branch and `bal`/`jr` sequences with different delay-slot arrangements.
- `TESTINST3j` and `TESTINST3ja` test `j`, `jal`, `jalr`, and `jr` combinations using `dla` to materialize label addresses.
- `TESTINST4` tests two-register conditionals (`beq`, `bne`).
- `TESTINST5` tests one-register conditionals and pseudo-forms (`beqz`, `bnez`, `bgez`, `bgtz`, `blez`, `bltz`).
- `TESTINST6` tests link variants (`bgezal`, `bltzal`) on pre-r6.
- `TESTINST4l`, `TESTINST5l`, and `TESTINST6l` test branch-likely behavior where delay-slot execution depends on whether the branch is taken.

## Control Flow
`main` runs a fixed sequence of sections. It starts with basic `b` cases, a second `b` set with a non-nop delay slot, and `b, bal, jr`. It then tests `beq`, `bne`, zero/nonzero and signed one-register branch predicates across representative positive, zero, negative, and bit-pattern inputs. Pre-r6 builds additionally run branch-and-link and branch-likely sections. The tail always tests `j, jal, jr` and `j, jalr, jr`. Each macro accumulates different constants in an output register depending on which path and delay slots executed, then prints the observed integer result.

## Dependencies
The file depends on `<stdio.h>`, GCC inline assembly, MIPS64 register names, and assembler support for `.set noreorder` and `dla`. Some sections depend on `__mips_isa_rev < 6` because branch-likely and legacy link forms are not valid for r6.

## Integration Points
The test is registered in `Makefile.am` as `branches` and distributed with `branches.vgtest`, `branches.stdout.exp`, and `branches.stdout.exp-r6`. It is an integration test for Valgrind's control-flow translation, delay-slot modeling, link register behavior, and ISA-revision-specific branch availability.

## Risks
The source relies on handcrafted path-sum constants, so small edits to delay-slot instructions require synchronized expected-output updates. Pseudo-instructions like `beqz`, `bnez`, and `dla` depend on assembler expansion while `.set noreorder` constrains scheduling. Expected outputs must be selected by ISA revision because r6 excludes branch-likely/link sections.

## Test/Build Signals
Passing runs print section headers and deterministic `out` values for each branch case. The r6 expected output is shorter because pre-r6-only sections are omitted. Mismatches identify branch predicate errors, delay-slot execution errors, bad label target calculation, or broken `$ra` handling for jump-and-link sequences.
