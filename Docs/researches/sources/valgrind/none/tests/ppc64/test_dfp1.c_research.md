# Research: sources/valgrind/none/tests/ppc64/test_dfp1.c

## Purpose
`test_dfp1.c` exercises core decimal floating-point arithmetic and FPSCR decimal rounding state. It covers DFP add, subtract, multiply, and divide in 64-bit and 128-bit forms, their dot variants where enabled by the harness, decimal rounding mode effects, and moving rounding fields to/from FPSCR.

## Important APIs/data structures
Global register variables bind `f14` through `f19` to fixed FPRs so inline assembly can model DFP operand/result registers directly. `_test_dadd`, `_test_dsub`, `_test_dmul`, `_test_ddiv`, and their `q` variants execute the actual DFP arithmetic instructions, optionally with a trailing dot controlled by `do_dot`. `_test_mffs` and `_test_mtfsf` access FPSCR.

The main operand tables are `dfp128_vals`, `dfp64_vals`, `dfp_2args_x2`, and `dfp_2args_x1`. `dfp_test_t` describes each instruction group: wrapper function, name, argument-index table, number of cases, precision, printed operator, and condition-register support flag.

## Control flow
`test_dfp_two_arg_ops` iterates over `dfp_two_arg_tests`. For each instruction group it runs once without dot and once with dot. It loads DFP encodings from the operand tables into `f14`/`f16` and, for quad tests, `f15`/`f17`, clears FPSCR/CR/XER, invokes the wrapper, reads CR, and prints raw result words from `f18`/`f19`.

`test_rounding_modes` programs each decimal rounding mode by editing FPSCR bits, runs `dmul` against chosen operands, and bumps one operand to expose differences across modes. `test_move_toFrom_fpscr` verifies binary and decimal rounding-mode fields through `mtfsf`/`mffs`. `main` runs the three high-level test categories when `HAS_DFP` is defined.

## Dependencies
The file depends on compiler and assembler support for DFP instructions and `_Decimal`-capable ppc floating registers, GNU inline assembly, and the `HAS_DFP` feature macro. It uses raw aliasing through `double *` and `unsigned long long *` to transfer bit patterns into FPRs.

## Integration points
This is the first DFP testsuite executable in the ppc64 series and establishes common table-driven patterns reused in later DFP files. Its stdout is compared by Valgrind expected files to catch VEX translation regressions in arithmetic results, FPSCR decimal rounding, and CR handling for dot forms.

## Risks
The code depends on exact FPR pair conventions for 128-bit DFP values. Strict-aliasing-sensitive casts are deliberate test mechanics; compiler option changes could affect them. Decimal rounding bits are edited by raw FPSCR masks, so bit-position mistakes produce broad output churn. The dot-form `cr_supported` flag is currently false for arithmetic groups, so adding CR assertions requires expected-output and semantics review.

## Test/build signals
When `HAS_DFP` is not defined, the expected signal is `HAS_DFP not detected.`. Supported runs should produce stable raw-hex result tables under the headings for arithmetic, rounding modes, and FPSCR moves. Build failures imply missing DFP assembler/compiler support; result drift points to DFP arithmetic, FPR-pair, or FPSCR modeling changes.
