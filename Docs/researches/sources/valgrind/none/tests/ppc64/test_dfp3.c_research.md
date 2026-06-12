# Research: sources/valgrind/none/tests/ppc64/test_dfp3.c

## Purpose
`test_dfp3.c` tests DFP compare, rounding-to-integer, exponent insert/extract, reround, quantize, and quantize-immediate instructions for both 64-bit and 128-bit decimal floating-point values. It is the broadest of the listed DFP instruction harnesses.

## Important APIs/data structures
Instruction wrappers cover `drintx`, `drintn`, `diex`, `dxex`, `dcmpo`, `dcmpu`, quad variants of those instructions, `drrnd`, `drrndq`, `dqua`, `dquaq`, `dquai`, and `dquaiq`. The immediate-operand wrappers use switch statements so BF, RMC, R, and TE values are encoded as assembler immediates.

Shared data includes fixed FPR register variables, `dfp128_vals`, `dfp64_vals`, pair-index table `dfp_2args_x1`, `TE_vals`, `dfp_test_t`, and `dfp_one_arg_test_t`. The driver tables group instructions by behavior: compare, integer rounding, exponent insert/extract, reround, quantize, and quantize-immediate.

## Control flow
Each high-level test function walks its descriptor table and operand table, loads selected raw encodings into `f14`/`f16` and `f15`/`f17` for quad operands, invokes the wrapper, and prints raw results. Compare tests clear FPSCR/CR/XER, run each compare for BF 0 and BF 5, then extract the selected CR field. Rounding tests iterate R and RMC combinations. Reround tests vary reference significand values. Exponent insertion tests use precision-dependent target exponent values; extraction tests run once per operand. Quantize tests iterate RMC, while quantize-immediate tests iterate `TE_vals` and RMC.

## Dependencies
The source depends on `HAS_DFP`, GNU inline assembly, ppc DFP assembler support, fixed FPR register names, and raw word aliasing through `double`. It also assumes the ppc64 CR field layout for extracting compare results from `mfcr`.

## Integration points
This file plugs into Valgrind's DFP tests after arithmetic and conversion coverage. It stresses many instruction forms with immediates and CR results, so it is a key signal for VEX decoder correctness, immediate-field handling, and condition-register writes.

## Risks
The wrappers intentionally reject unsupported immediate values; table changes must stay within the switch cases or tests silently print invalid-input diagnostics. Quad paths require correct paired-FPR handling. Compare output depends on CR field extraction, while other groups depend on raw result FPRs. Because many instructions have quiet/signaling NaN behavior, minor changes to exception or FPSCR handling may produce widespread output drift.

## Test/build signals
Without DFP support the only expected output is the skip line. Supported output appears under six headings: compare, round, insert/extract, reround, quantize, and quantize immediate. Build failures are usually assembler-feature failures. Runtime diagnostics about invalid inputs indicate inconsistent test tables; result or CR differences indicate DFP translation/modeling changes.
