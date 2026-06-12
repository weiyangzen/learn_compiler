# Research: sources/valgrind/none/tests/ppc64/test_isa_2_06_part1.c

## Purpose

This file is a PowerPC/VSX ISA 2.06 regression test driver for Valgrind's `none/tests/ppc64` suite. When `HAS_VSX` is defined, it exercises a broad first slice of ISA 2.06 instructions: VSX loads and stores, VSX logical operations, byte-reversed load, population count, `lfiwzx`, floating-point conversions, `ftdiv`, VSX scalar double-precision arithmetic and comparisons, scalar conversion, move, and permute instructions. The test prints deterministic textual traces that are intended to be compared with Valgrind expected-output files.

## Important APIs/Data Structures

- `test_func_t` is the common no-argument callback type for tiny inline-assembly instruction wrappers.
- Register-bound globals `r14`-`r17` and `f14`-`f17` pin operands/results to PowerPC GPR/FPR registers used by the inline assembly.
- CR/XER/FPSCR helpers (`SET_CR`, `GET_CR`, `SET_XER`, `GET_XER`, `SET_FPSCR_ZERO`) isolate condition-code-sensitive tests.
- `build_fargs_table()` creates a small double-precision argument corpus for conversion instructions.
- `build_special_fargs_table()` creates finite, zero, infinity, NaN, denormal, and extra finite double values for VSX floating-point edge coverage.
- `fp_test_args_t` stores input indexes and expected CR flags for compare/test instructions.
- `ldst_test_t`, `logic_test_t`, `move_test_t`, `permute_test_t`, `fp_test_t`, `vx_fp_test_t`, and `xs_conv_test_t` describe instruction groups, operands, expected traversal size, and per-group behavior.
- `all_tests[]` is the top-level ordered harness table.

## Control Flow

`main()` is active only under `HAS_VSX`. It iterates `all_tests[]`, prints each category name, and calls the category function.

The test categories use table-driven loops. Load/store tests dispatch to `do_load_test()` or `do_store_test()` based on `VSX_LOAD`, `VSX_LOAD_SPLAT`, or `VSX_STORE`. Logic, move, permute, scalar FP conversion, VSX FP, and scalar conversion categories each iterate their own descriptor arrays until a NULL sentinel.

Each instruction wrapper is a small `static void test_*()` function containing one inline assembly instruction. More complex instruction families use flags such as `do_cmpudp` and `do_adp` to run related opcode forms, for example `xscmpudp` versus `xscmpodp` or `xsmaddadp` versus `xsmaddmdp`.

## Dependencies

The file depends on C library headers for printing, memory allocation, fixed-width types, and memory copying. It depends on `<altivec.h>`, GCC/PowerPC inline assembly syntax, VSX register constraints, and Valgrind build defines such as `HAS_VSX`, `VGP_ppc64le_linux`, and `__powerpc64__`. The file has no include of project-local helpers; it is mostly self-contained.

## Integration Points

This is integrated as a Valgrind `none/tests/ppc64` executable source. Build-system feature detection controls whether the substantive test body is compiled. Its stdout is the contract with test expectation files: instruction names, raw hex operands, raw hex results, CR flags, and error messages for CR mismatches.

Endianness integration is explicit through `isLE`, with many vector element selections adjusted for little-endian VSX lane numbering. `__powerpc64__` additionally gates 64-bit-only instructions such as `ldbrx` and `popcntd`.

## Risks

- The harness is sensitive to compiler support for exact PowerPC inline assembly mnemonics and constraints.
- CR/FPSCR-dependent results can change if setup/reset calls move away from the instruction under test.
- Endian lane handling is manual and easy to break when adding vector or scalar VSX cases.
- Some output is raw implementation behavior rather than numerically asserted expected values; regressions are caught by expected-output diffs.
- The file mutates global register-bound variables and global vector operands, so category functions are not reentrant.

## Test/Build Signals

Useful build signals are successful compilation with `HAS_VSX`, `<altivec.h>`, and appropriate PPC/VSX compiler flags. Useful runtime signals are stable stdout sections for every `all_tests[]` category, no unexpected `Error: Expected CR flags` lines, correct execution on both endian configurations, and graceful no-op behavior when `HAS_VSX` is not defined.
