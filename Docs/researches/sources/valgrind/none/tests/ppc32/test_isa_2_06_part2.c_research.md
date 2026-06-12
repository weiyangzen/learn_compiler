# Research: sources/valgrind/none/tests/ppc32/test_isa_2_06_part2.c

## Purpose

`test_isa_2_06_part2.c` is a Valgrind "none" regression test for a subset of Power ISA 2.06 VSX, scalar division, floating-point conversion, and related PPC instructions. It emits deterministic textual traces of instruction inputs, outputs, CR/XER/FPSCR side effects, and selected vector lane results so Valgrind's PPC decoder and execution model can be compared against expected output.

## Important APIs and Data Structures

- Build guard: almost all test logic is compiled only under `HAS_VSX`; otherwise `main()` exits without exercising instructions.
- Fixed register bindings: `r14` through `r17` and `f14` through `f17` are global register variables used by inline assembly test snippets.
- Machine-state helpers: `SET_CR`, `SET_XER`, `GET_CR`, `GET_XER`, `GET_CR_XER`, `SET_CR_XER_ZERO`, and `SET_FPSCR_ZERO`.
- Floating input tables: `fp_test_args_t`, `fp_cmp_tests`, `two_arg_fp_tests`, `spec_fargs`, `spec_sp_fargs`, and `build_special_fargs_table()`.
- Test descriptors: `vx_fp_test_t`, `simple_test_t`, `div_ext_test_t`, and `test_table_t`.
- Instruction wrappers include VSX compare/arithmetic/conversion helpers such as `test_xvcmpeqdp`, `test_xsnmsub`, `test_xssqrtdp`, `test_xstdivdp`, `test_xvresp`, `test_xxsel`, `test_xxspltw`, scalar division helpers such as `test_divweu` and optional 64-bit-only helpers, and conversion helpers such as `test_fctiduz`, `test_fctidu`, `test_fctiwuz`, and `test_fctiwu`.

## Control Flow

`main()` parses `-d`, `-o`, `-A`, and `-h` into a bitmask for scalar division tests versus other tests. It then walks `all_tests`, prints the category name for selected groups, and calls each category function.

The category functions build or reuse floating-point argument tables, load global register variables, clear FPSCR/CR/XER as needed, call an inline assembly wrapper, read outputs back from bound registers or vector storage, and print normalized result lines. Vector and scalar floating-point loops are split by operand shape: one-argument vector operations, two-argument vector operations, scalar operations, add/sub/mul fused forms, and conversion tests. Division extension tests iterate integer edge cases and record CR/XER flags in `div_flags` and `div_xer`.

## Dependencies

The file depends on PPC GNU C inline assembly, VSX/AltiVec support via `<altivec.h>`, register names accepted by the compiler, `getopt()`, allocation/freeing from libc, and target/compiler defines such as `HAS_VSX`, `__powerpc64__`, and `VGP_ppc64le_linux`. Some instructions and output widths are conditional on 64-bit PPC.

## Integration Points

This source is part of Valgrind's `none/tests/ppc32` instruction regression suite. Its stdout is intended to be consumed by Valgrind test expected-output machinery. The command-line grouping isolates scalar division instructions from the rest because ISA 3.0 FPSCR differences can affect arithmetic flags and require separate expected output sets.

## Risks

The test is sensitive to exact compiler register allocation and inline assembly constraints. Endianness and 32-bit versus 64-bit PPC alter vector lane interpretation and available instructions. Floating-point NaN, reciprocal estimate, and FPSCR behavior can vary across hardware and emulation, so result formatting and masks must stay aligned with the intended Valgrind semantics. Several helpers allocate shared special-argument tables, so early returns or future changes must preserve cleanup in `main()`.

## Test and Build Signals

Build signals are successful PPC builds with `HAS_VSX`, `<altivec.h>`, and the relevant ISA enabled. Runtime signals are category headers followed by stable instruction result traces, correct filtering by `-d`, `-o`, and `-A`, and successful cleanup of `spec_fargs` and `spec_sp_fargs`. On targets without `HAS_VSX`, the test should compile but perform no instruction checks.
