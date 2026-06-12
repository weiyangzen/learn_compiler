# Research: sources/valgrind/none/tests/mips64/MIPS64r6int.c

## Purpose
This is a large MIPS64 ISA revision 6 integer-instruction regression test. It validates Valgrind's emulation of r6 integer operations that differ from or were added after older MIPS revisions, using exhaustive fixed operand combinations and register aliasing cases.

## Important APIs/Data Structures
- `mem[]` is a twelve-element operand table covering zero, all-ones, signed extremes, mixed byte patterns, and small constants.
- `TEST_3R`, `TEST_3R2b`, `TEST_2R`, `TEST_2Rb`, and `TEST_Rb` are inline-assembly harness macros for three-register, three-register-plus-immediate, two-register, two-register-plus-immediate, and in-place immediate instructions.
- The tested instruction families include `div`, `mod`, `divu`, `modu`, `mul`, `muh`, `mulu`, `muhu`, `seleqz`, `selnez`, `align`, `lsa`, `aui`, `lui`, and `bitswap`.
- Output lines print the instruction name plus destination/source values in fixed-width hex.

## Control Flow
`main` is guarded by `#if (__mips_isa_rev>=6)`. Within that guard it prints an instruction-family header, then invokes the relevant macro over many combinations from `mem[]`. The division, modulo, multiply-high, and select tests use dense pairwise operand coverage. `align` and `lsa` additionally pass immediate selector/scale values. `aui`, `lui`, and `bitswap` cover immediate and unary transformations. The program returns zero after all enabled cases.

## Dependencies
The file depends on `<stdio.h>`, a MIPS64 r6-capable assembler, GCC inline assembly, and compiler-defined `__mips_isa_rev`. It does not include shared Valgrind helper headers; its instruction scaffolding is local to the file. The expected stdout is represented by `MIPS64r6int.stdout.exp` and the test is registered by `MIPS64r6int.vgtest` and the MIPS64 makefile.

## Integration Points
This source directly probes Valgrind's MIPS64 r6 instruction decoder and IR lowering. Register aliasing cases, such as destination registers matching source registers in some macro invocations, are part of the test surface. The output contract is large but simple: each instruction invocation prints the produced destination register and original operands.

## Risks
The test compiles to nearly no meaningful body on non-r6 targets, so running it under the wrong build flags can appear as a vacuous pass unless the harness selects it correctly. Division and modulo cases include zero operands as part of r6 semantics coverage, so emulation must match architectural behavior. The file is repetitive by design; mechanical edits risk dropping operand combinations or aliasing cases that catch translator bugs.

## Test/Build Signals
A valid r6 run emits section headers for all tested instruction families and thousands of deterministic hex result lines matching `MIPS64r6int.stdout.exp`. Build failures point to missing r6 assembler support. Output mismatches identify decoder, signedness, immediate handling, or register writeback errors in Valgrind's MIPS64 r6 path.
