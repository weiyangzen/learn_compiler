# Research: sources/valgrind/none/tests/ppc32/test_dfp3.c

## Purpose

`test_dfp3.c` exercises a broad set of PowerPC decimal floating-point compare, rounding, exponent insertion/extraction, rerounding, and quantize instructions. It covers both long decimal and quad decimal forms: compare ordered/unordered, round-to-integral, insert/extract exponent, reround, quantize, and quantize-immediate.

The file is active only when `HAS_DFP` is defined; otherwise the executable prints `HAS_DFP not detected.`.

## Important APIs/Data Structures

Global register variables `f14` through `f19` provide stable operands/results for inline assembly. CR, XER, and FPSCR macros are used to reset machine state and read condition-register outcomes.

Instruction wrappers include `_test_drintx`, `_test_drintn`, `_test_diex`, `_test_dxex`, `_test_dcmpo`, `_test_dcmpu`, and their quad variants, plus `_test_drrnd`, `_test_drrndq`, `_test_dqua`, `_test_dquaq`, `_test_dquai`, and `_test_dquaiq`. Switch statements are used where PowerPC instruction fields must be assembler immediates.

`dfp64_vals` and `dfp128_vals` hold raw finite, zero, NaN, signaling-NaN, and infinity encodings. `dfp_2args_x1` selects input pairs. `TE_vals` constrains quantize-immediate target exponents to `-16`, `-2`, `0`, and `5`. `dfp_test_t` and `dfp_one_arg_test_t` drive the table-based execution.

## Control Flow

`main()` iterates `all_tests`, which dispatches six categories: compares, round-to-integral, insert/extract exponent, reround, quantize, and quantize-immediate.

`test_dfp_cmp_ops()` tests `dcmpo`, `dcmpoq`, `dcmpu`, and `dcmpuq` over selected operand pairs and two CR fields (`BF=0` and `BF=5`). It resets FPSCR/CR/XER, executes the comparison, extracts the relevant four CR bits, and prints the result.

`test_dfp_rint_ops()` runs `drintn`, `drintnq`, `drintx`, and `drintxq` for each input over all combinations of `R` and `RMC`, printing the combined rounding-mode number.

`test_dfp_xiex_ops()` distinguishes exponent insertion (`diex`, `diexq`) from extraction (`dxex`, `dxexq`) by instruction name. Insert tests use a target-exponent array adjusted for long versus quad biased exponent ranges; extract tests execute once per input.

`test_dfp_rrnd_ops()`, `test_dfp_qua_ops()`, and `test_dfp_quai_ops()` iterate reference significance, RMC values, operand pairs, and immediate target exponents respectively, then print raw long or quad results.

## Dependencies

The file depends on PowerPC DFP inline assembly and GCC register-variable extensions. It uses only standard C headers, but its effective dependencies are the Valgrind PPC test build configuration, assembler DFP support, and runtime hardware support for the tested opcodes.

## Integration Points

This standalone test integrates through deterministic stdout. Expected-output files in the Valgrind test suite are likely sensitive to exact formatting, including BF/RMC/TE labels and raw hexadecimal encodings.

The table arrays are the main maintenance points. New cases should be added by extending the relevant wrapper/table pair while preserving immediate-field switch patterns so the assembler sees literal immediates.

## Risks

The source has several intentional-looking but brittle implementation choices: fixed registers, `double` bit reinterpretation, and quad values split across neighboring FPRs. These choices are necessary for instruction testing but sensitive to compiler and ABI changes.

The immediate-value wrappers silently do nothing for switch cases outside those explicitly emitted, after printing an error in some paths. Test tables must therefore stay within wrapper-supported RMC, BF, and TE ranges.

Comments near `NUM_DFP_VALS` appear truncated (`If that length is changed, t`), which does not affect behavior but weakens maintainability around value-table synchronization.

## Test/Build Signals

Successful `HAS_DFP` execution prints headings for compare, round, insert/extract, reround, quantize, and quantize-immediate instruction groups. Important signals are CR nibble outputs for compare tests, visible coverage of both BF values, all R/RMC combinations for round instructions, and raw long/quad results for all decimal value classes.

Without `HAS_DFP`, the expected build/runtime signal is the fallback message `HAS_DFP not detected.`.
