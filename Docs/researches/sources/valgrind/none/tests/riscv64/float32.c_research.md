# Research: sources/valgrind/none/tests/riscv64/float32.c

## Purpose
This RV64F test validates single-precision floating-point instruction behavior, including memory access, fused operations, arithmetic, comparisons, sign injection, classification, and integer/float conversions.

## Important APIs/data structures
The file includes `testinst.h` and uses macros such as `TESTINST_1_1_FLOAD`, `TESTINST_0_2_FSTORE`, `TESTINST_1_3_F`, `TESTINST_1_2_F`, `TESTINST_1_1_F`, and `TESTINST_1_1_FI`. Functions are `test_float32_shared()` and `test_float32_additions()`.

## Control flow
`main()` calls shared and addition sections. The shared section begins with `flw`/`fsw`, then covers `fmadd.s`, `fmsub.s`, `fnmsub.s`, `fnmadd.s`, and arithmetic under static and dynamic rounding modes. Later sections cover square root, min/max, comparisons, conversions, moves, and nan-boxing checks.

## Dependencies
It depends on RV64 assembler support for the F extension, floating-point CSR behavior, and the macro harness's ability to set `frm` and inspect exception flags.

## Integration points
The test drives Valgrind's RV64 single-precision decoder and FP semantics, including IEEE edge cases such as infinities, NaNs, underflow, overflow, inexact, and invalid-operation flags.

## Risks
NaN canonicalization, nan-boxing, dynamic rounding, and exception-flag updates are high-risk. Host FP differences must be hidden by Valgrind's guest semantics.

## Test/build signals
Expected output matches `float32.stdout.exp`. Any mismatch usually indicates FP result, rounding-mode, flag, load/store, or conversion emulation regression.
