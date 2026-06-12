# Research: sources/valgrind/none/tests/riscv64/float64.c

## Purpose
This RV64D test validates double-precision floating-point instructions and RV64-specific conversion/move behavior.

## Important APIs/data structures
The file includes `testinst.h` and uses the same FP macro family as the single-precision test, with double-width bit patterns. The top-level functions are `test_float64_shared()` and `test_float64_additions()`.

## Control flow
`main()` runs shared then addition tests. The shared section tests `fld`/`fsd`, fused multiply-add/subtract variants, arithmetic operations, division, square root, min/max, sign injection, comparisons, classification, and conversions. The additions section covers RV64-only conversions with long and unsigned long plus `fmv.d.x`.

## Dependencies
It requires RV64 assembler support for the D extension, floating-point registers/CSRs, and the `testinst.h` inline-assembly harness.

## Integration points
The file is the double-precision counterpart to `float32.c` in the RV64 none-test suite. It exercises Valgrind's FP decoder, IEEE-754 semantics, exception flags, and integer conversion paths.

## Risks
Double precision expands boundary cases around DBL min/max, subnormals, rounding at 53-bit precision, and unsigned 64-bit conversion. Incorrect CSR flag handling can produce subtle output mismatches.

## Test/build signals
Successful runs produce deterministic output matching `float64.stdout.exp`. Build failures point to missing RV64D assembler support; output diffs identify FP semantic regressions.
