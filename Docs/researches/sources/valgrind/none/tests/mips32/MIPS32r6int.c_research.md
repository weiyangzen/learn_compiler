# Research: sources/valgrind/none/tests/mips32/MIPS32r6int.c

## Purpose
This file is a MIPS32 Release 6 integer-instruction regression test for Valgrind's `none` test suite. It exercises R6 integer instructions through inline assembly and emits deterministic stdout lines that can be compared with `MIPS32r6int.stdout.exp`.

## Important APIs/Data Structures
- `mem[]` is the shared operand corpus, covering zero, all-ones, signed extrema, mixed bit patterns, small positive values, and byte-pattern constants.
- `TEST_3R`, `TEST_3R2b`, `TEST_2R`, `TEST_2Rb`, and `TEST_Rb` are macro test harnesses for register-register, register-register-immediate, register-immediate, and unary-immediate instructions.
- Tested mnemonics include `div`, `mod`, `divu`, `modu`, `mul`, `muh`, `mulu`, `muhu`, `seleqz`, `selnez`, `align`, `lsa`, `aui`, `lui`, and `bitswap`.

## Control Flow
`main` is compiled as an active test only when `__mips_isa_rev >= 6`. It prints instruction section labels, then expands large operand matrices through the test macros. Each macro initializes destination and source registers, executes one target instruction, copies the destination register back to a C variable, and prints the instruction name plus observed register state.

## Dependencies
The file depends on `<stdio.h>`, GCC-style inline assembly, MIPS register names, and assembler support for MIPS32 R6 mnemonics. It relies on the compiler defining `__mips_isa_rev` and on the build system passing the appropriate 32-bit MIPS flags.

## Integration Points
`Makefile.am` lists `MIPS32r6int` in `check_PROGRAMS` and distributes `MIPS32r6int.vgtest` plus `MIPS32r6int.stdout.exp`. The `.vgtest` file is the Valgrind harness entry point, while stdout comparison validates instruction semantics.

## Risks
The file is extremely macro-expanded, so missed cases or accidental register aliasing can be hard to review manually. Some cases intentionally reuse destination and source registers, which is valuable coverage but fragile if macro constraints or clobbers change. On non-R6 toolchains the guarded body does nothing, so a build may succeed without executing the intended coverage.

## Test/Build Signals
Strong signals are successful MIPS R6 assembly, successful execution under Valgrind, and exact stdout match against `MIPS32r6int.stdout.exp`. Failures usually indicate unsupported assembler mnemonics, incorrect instruction translation, register clobber mistakes, or an ISA revision mismatch.
