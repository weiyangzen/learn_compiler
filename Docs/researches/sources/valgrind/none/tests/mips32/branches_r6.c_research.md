# Research: sources/valgrind/none/tests/mips32/branches_r6.c

## Purpose
This file tests MIPS Release 6 compact branch and compact jump instructions. It focuses on R6 forms that differ from classic delay-slot branches.

## Important APIs/Data Structures
- `LOAD_ADDRESS` selects `dla` for 64-bit MIPS and `la` otherwise.
- `TESTINST1` tests label-offset compact unconditional branches such as `balc` and `bc`.
- `TESTINST2`, `TESTINST3`, and `TESTINST4` test one-register, one-register compact, and two-register compact conditional branches.
- `TESTINST3ja` tests compact indirect jump/link forms `jialc` and `jic`, including whether `$ra` receives the expected address.

## Control Flow
`main` is active only when `__mips_isa_rev >= 6`. It prints a heading for each R6 branch family, then expands operand cases for link compact branches, zero/nonzero compact branches, signed and unsigned comparisons, overflow/no-overflow branches, and indirect compact jumps. Each macro emits a path-coded integer result.

## Dependencies
The file depends on `<stdio.h>`, GCC inline assembly, MIPS R6 assembler support, named MIPS registers, and address-loading pseudo-instructions compatible with the current word size.

## Integration Points
`Makefile.am` builds `branches_r6` and distributes `branches_r6.vgtest` plus `branches_r6.stdout.exp`. This file pairs with `branches.c`, separating R6 compact branch coverage from legacy branch coverage.

## Risks
R6-only mnemonics require matching compiler and assembler flags. Some macro invocations use numeric register names such as `12`, `13`, `14`, and `15`, so refactors must preserve assembler syntax expectations. The `jialc`/`jic` checks depend on exact return-address behavior.

## Test/Build Signals
Expected output is a deterministic sequence of compact branch headings and result lines. Build failures indicate missing R6 assembler support; stdout mismatches suggest compact branch target, link-register, comparison, overflow, or address calculation problems.
