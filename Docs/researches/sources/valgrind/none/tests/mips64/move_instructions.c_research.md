# Research: sources/valgrind/none/tests/mips64/move_instructions.c

## Purpose
This file tests MIPS64 move instructions involving general-purpose registers, FPU registers, and floating-point condition codes. It covers transfer between GPR and FPR (`mtc1`, `mfc1`, `dmtc1`, `dmfc1`), FPU moves (`mov.s`, `mov.d`), conditional FPU moves (`movf.s`, `movt.d`, `movn.s`, `movz.d`), and pre-r6 integer conditional moves driven by FPU condition codes (`movf`, `movt`).

## Important APIs/data structures
The file defines `reg_val_f`, `fs1_f`, and `fs2_f` as floating-point operand tables. Local macros `TEST1` and `TEST2` test GPR-to-FPR-to-GPR transfer paths for single and double values. Pre-r6 `TEST3` and `TEST3d` test condition-code-controlled FPU moves. `TEST4` and `TEST4d` test `movn`/`movz` using an integer RT condition. Pre-r6 `TEST5` tests integer `movf`/`movt` using `$fcc0`.

## Control flow
`main()` is gated by `__mips_hard_float`. It initializes integer register fixtures via `init_reg_val2()` and loops over `N`, applying `TEST1` and `TEST2` to both `reg_val1` and `reg_val2`. On pre-r6 targets it then prints instruction-family banners and executes explicit matrices of offsets and condition values for `MOVF.S/D`, `MOVN.S/D`, `MOVT.S/D`, `MOVZ.S/D`, and integer `MOVF`/`MOVT`.

## Dependencies
The file includes `stdio.h` and `const.h`. It depends on `N`, `reg_val1`, `reg_val2`, and `init_reg_val2()` from included support. It uses only local macros for instruction execution. Pre-r6 sections depend on `__mips_isa_rev < 6`.

## Integration points
This is the move-instruction counterpart to the arithmetic and branch FPU tests. It verifies that Valgrind preserves bit patterns across GPR/FPR boundaries and respects conditional move predicates derived from integer registers or FPU condition codes.

## Risks
The file is entirely inactive on soft-float builds. Several macro calls omit semicolons but remain valid because the macro expands to a block; this style is fragile for future edits. In `fs2_f`, the initializer text `23.04        -1.0` forms a subtraction expression rather than two comma-separated values, which may be intentional expected-output history or a data typo. Conditional move coverage is pre-r6-only for several instruction forms.

## Test/build signals
Good signals are successful hard-float compilation and exact stdout across transfer, FPU conditional move, and integer conditional move sections. r6 output should include only the non-pre-r6 transfer and `movn`/`movz` portions that remain enabled by the guards.
