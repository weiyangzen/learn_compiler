# Research: sources/valgrind/none/tests/mips64/arithmetic_instruction.c

## Purpose
This source tests MIPS64 arithmetic and comparison instructions under Valgrind. It covers both pre-r6 instruction families and the reduced/changed r6 set, using shared operand tables and macro-generated inline assembly from local headers.

## Important APIs/Data Structures
- `arithmetic_op` enumerates the instruction families to exercise. The enum differs under `__mips_isa_rev < 6`, excluding removed instructions on r6.
- `init_reg_val2()`, `reg_val1`, `reg_val2`, and `N` come from `const.h` and initialize/register operand corpora.
- `TEST1`, `TEST2`, `TEST3`, `TEST4`, and `TEST5` come from `macro_int.h` and emit inline assembly for different instruction shapes and result-capture conventions.
- Covered instructions include add/subtract variants, count-leading-one/zero, 64-bit add/subtract, division/multiply and multiply-accumulate on older ISAs, move-on-condition, sign extension, and set-less-than variants.

## Control Flow
`main` initializes register-value data, then iterates `op` from `ADD` through `SUBU` and `i` over all operand entries. A `switch` maps each enum value to one or more macro invocations with selected registers and immediate constants. Preprocessor guards exclude instructions that do not exist for the active ISA revision. Some cases skip values that would produce architecturally unpredictable behavior, such as division by zero or selected overflowing subtract inputs.

## Dependencies
The file depends on `<stdio.h>`, `const.h`, `macro_int.h`, MIPS64 compiler macros, and GCC inline assembly encapsulated by the helper macros. It is registered as `arithmetic_instruction` in the MIPS64 makefile, with expected stdout variants for mips64, mips64r2, and mips64r6.

## Integration Points
The test is a broad integration point between shared test-value headers and Valgrind's MIPS64 integer instruction decoder. Expected output variants reflect ISA-level differences. The macro layer is shared with other MIPS integer tests, so changes to `macro_int.h` would alter this file's runtime behavior without changing this source.

## Risks
The code intentionally avoids some unpredictable cases but still relies on comments and manual conditions to keep the tested set architectural. Incorrect `__mips_isa_rev` flags can compile the wrong enum and expected-output pairing. Because output is generated through macros, a defect in a shared macro can produce widespread failures that look like instruction-specific regressions.

## Test/Build Signals
Passing runs emit deterministic lines for every enabled arithmetic operation and operand pair, matching the expected file for the selected ISA revision. Failure patterns include missing sections under the wrong r6 guard, wrong signedness or overflow behavior, HI/LO result mismatches for legacy multiply/divide macros, and assembler errors for removed instructions.
