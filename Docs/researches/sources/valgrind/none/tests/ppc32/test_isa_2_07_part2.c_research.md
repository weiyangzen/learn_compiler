# Research: sources/valgrind/none/tests/ppc32/test_isa_2_07_part2.c

## Purpose

`test_isa_2_07_part2.c` is a focused ISA 2.07 VSX regression test for scalar single-precision operations, VSX conversions, VSX logical instructions, and VSX load/store forms. It extends the ISA 2.06-style floating harness to cover newer instructions and prints deterministic result records for Valgrind validation.

## Important APIs and Data Structures

- Build guard: test logic is present only under `HAS_ISA_2_07`; unsupported builds print `NO ISA 2.07 SUPPORT`.
- Fixed registers: `r14`-`r17` and `f14`-`f17` are bound to PPC registers for assembly operands.
- State helpers: CR, XER, and FPSCR macros reset or read architectural state.
- Floating input generation: `build_special_fargs_table()` creates double and single special-value tables using `register_farg()` and `register_sp_farg()`.
- Vector argument storage: `vstg`, `viargs`, and `vdargs` provide aligned memory for load/store and vector operand tests.
- Test descriptors: `vx_fp_test_basic_t`, `vx_fp_test2_t`, `ldst_test_t`, `xs_conv_test_t`, `logic_test_t`, and `test_table_t`.
- Instruction groups cover `xsmadd*sp`, `xsmsub*sp`, `xsnmadd*sp`, `xsnmsub*sp`, `xscvdpspn`, `xscvspdpn`, `xsresp`, `xsrsp`, `xsrsqrtesp`, `xssqrtsp`, `xsaddsp`, `xssubsp`, `xsdivsp`, `xsmulsp`, `xscvsxdsp`, `xscvuxdsp`, `stxsspx`, `stxsiwx`, `lxsiwax`, `lxsiwzx`, `lxsspx`, `xxleqv`, `xxlorc`, and `xxlnand`.

## Control Flow

`main()` simply walks `all_tests`, prints each category label, and calls the runner. There is no command-line filtering in this file.

`test_vx_fp_ops()` and `test_vsx_two_fp_arg()` iterate `vx_math_tests`, load vector inputs from special floating tables, toggle add-subtract versus multiply-subtract forms through `do_asp`, execute the wrapper, and print scalar/vector results. `test_vsx_one_fp_arg()` covers conversion, reciprocal estimate, rounding, and square-root paths, using `check_reciprocal_estimate()` for tolerant validation of estimate instructions. `test_ldst()` delegates to `_do_store_test()` and `_do_load_test()` to exercise indexed load/store forms against aligned buffers. `test_xs_conv_ops()` and `test_vsx_logic()` run conversion and logical wrappers against representative data.

## Dependencies

The file depends on ISA 2.07 assembler support, VSX/AltiVec compiler support, GNU register variables, libc allocation, and target macros for PPC word size and endianness. Reciprocal-estimate validation depends on floating arithmetic and intentionally avoids exact low-bit comparisons.

## Integration Points

This test contributes stdout-based expected results to Valgrind's PPC `none` test suite. It shares conventions, special floating values, and register-state helpers with `test_isa_2_06_part*.c`, while providing ISA 2.07-specific VSX coverage separate from the broader table-driven part 1 file.

## Risks

Because estimate instructions are allowed to vary, the tolerance logic must remain conservative enough to accept valid implementations while still catching broken emulation. Load/store tests rely on alignment, indexed address calculation, and correct lane formatting. Endianness changes vector lane layout, and instruction wrappers must use constraints that the compiler maps to VSX registers correctly.

## Test and Build Signals

Build signals are clean compilation when `HAS_ISA_2_07` and VSX/AltiVec support are available. Runtime signals are printed category headers for VSX floating-point, one-argument, logic, conversion, load/store, and two-argument tests, followed by stable result lines. Unsupported builds should print `NO ISA 2.07 SUPPORT`.
