# Research: sources/valgrind/none/tests/mips64/logical_instructions.c

## Purpose
This file tests MIPS64 logical integer instructions under Valgrind. It covers register-register operations `and`, `nor`, `or`, `xor`, immediate operations `andi`, `ori`, `xori`, and `lui`.

## Important APIs/data structures
The local `logical_op` enum drives the instruction family switch. The test uses `N`, `reg_val1`, `reg_val2`, and `init_reg_val2()` from included support, and the `macro_int.h` macros `TEST1`, `TEST2`, and `TEST6`. `TEST1` handles three-register operations, `TEST2` handles immediate operations, and `TEST6` handles `lui`.

## Control flow
`main()` initializes `reg_val2`, then iterates `op` from `AND` through `XORI`. For each operation it loops `i` from `0` to `N - 1`. Register-register operations test paired values from the start and reverse end of `reg_val1` and `reg_val2`, using both temporary and saved registers. Immediate operations test several masks or constants against both value arrays. `lui` runs only when `i == 0` because it does not depend on the data arrays.

## Dependencies
The file includes `stdio.h`, `const.h`, and `macro_int.h`. Within the listed files, `macro_int.h` supplies all inline assembly wrappers and output formatting. `const.h` is included and referenced through `N`, `reg_val1`, `reg_val2`, and helper declarations, but its contents are outside this work item.

## Integration points
This is a straightforward stdout-based instruction semantics test for the Valgrind MIPS64 integer translator. It shares the macro harness with other integer instruction tests and relies on the common register-value fixtures for broad bit-pattern coverage.

## Risks
The test checks printed architectural results rather than flags or exceptions; comments note that these logical operations should not raise overflow/arithmetic exceptions. Immediate coverage is limited to a small set of constants. Since the macros use fixed named registers, assembler ABI or reserved-register constraints can affect portability.

## Test/build signals
Successful compilation should produce a long deterministic trace of each instruction, output register, source values, and immediates. Any mismatch in bitwise results, sign/zero extension, or `lui` placement should surface as stdout differences.
