# Research: sources/valgrind/none/tests/ppc32/test_isa_2_06_part1.c

## Purpose

`test_isa_2_06_part1.c` is a broad Power ISA 2.06/POWER7-oriented Valgrind none-test, primarily covering VSX instructions and related floating-point/integer operations. Under `HAS_VSX`, it tests VSX loads/stores, logic, scalar moves, permutations, scalar floating-point operations, scalar integer conversions, `ftdiv`, `lfiwzx`, and POWER7 floating-point convert instructions. On 64-bit PowerPC builds it also tests `ldbrx` and `popcntd`.

If `HAS_VSX` is not defined, `main()` simply returns without printing test output.

## Important APIs/Data Structures

The file uses fixed register globals `r14` through `r17` and `f14` through `f17`, plus global vector registers represented by `vector unsigned int vec_out`, `vec_inA`, and `vec_inB`. CR/XER/FPSCR helper macros provide deterministic state setup around compare-like instructions.

Floating-point argument tables are built by `build_fargs_table()` and `build_special_fargs_table()`. They synthesize raw double encodings covering normal values and special cases, then store them in dynamically allocated global arrays.

Important test descriptors include `fp_test_args_t`, `p7_fp_test`, `vx_fp_test`, `xs_conv_test`, `ldst_test`, `vsx_logic_test`, `vsx_move_test`, and `vsx_permute_test`. Table arrays such as `ldst_tests`, `logic_tests`, `move_tests`, `permute_tests`, `fp_tests`, `vx_fp_tests`, and `xs_conv_tests` bind instruction wrappers to data and driver behavior.

## Control Flow

`main()` walks `all_tests` when `HAS_VSX` is defined. The table invokes drivers for VSX load/store, logic, optional 64-bit-only integer instructions, `lfiwzx`, POWER7 floating-point conversion, `ftdiv`, moves, permutations, VSX floating-point arithmetic/compare, and scalar integer conversions.

Instruction wrappers around lines 1088-1300 execute individual VSX or floating-point instructions using inline assembly. Driver functions prepare vector/register state, call wrappers through function pointers, and print raw hexadecimal inputs and outputs.

`test_ldst()` dispatches to `do_load_test()` or `do_store_test()` based on `vsx_ldst_type`. `test_vsx_logic()`, `test_move_ops()`, and `test_permute_ops()` copy fixed vector inputs, clear outputs, execute wrappers, and print vector lanes.

`test_vx_fp_ops()` is the most complex driver. It uses special floating-point values, handles compare versus arithmetic versus fused multiply-add/subtract categories, toggles between paired instruction variants such as `xscmpudp`/`xscmpodp` and `xsmaddadp`/`xsmaddmdp`, accounts for little-endian vector element placement with `isLE`, and checks expected CR flags for compare cases.

`test_xs_conv_ops()`, `test_p7_fpops()`, `test_ftdiv()`, and `test_lfiwzx()` cover scalar conversion and predicate instructions, printing raw binary results or CR nibbles.

## Dependencies

The source includes standard C headers, `<malloc.h>`, and `<altivec.h>` under `HAS_VSX`. It depends on GCC/PowerPC vector extensions, VSX register constraints (`wa`), PowerPC inline assembly, and Valgrind build macros such as `HAS_VSX`, `VGP_ppc64le_linux`, and `__powerpc64__`.

Endianness is handled through `isLE`, and several drivers adjust which vector doubleword is considered element zero on little-endian targets.

## Integration Points

This file is a high-density integration test for Valgrind's Power ISA 2.06 decoder and executor. Its stdout traces are likely compared against expected files by the none-test harness.

The all-tests table is the top-level integration point. Lower-level integration is table-driven: adding a new instruction usually requires a wrapper, a descriptor row, and possibly a driver category if the instruction has new operand/result behavior.

The 64-bit-only section is integrated through `#ifdef __powerpc64__`, so the same source can build different coverage depending on target word size.

## Risks

The file is highly ABI- and compiler-sensitive. It uses fixed registers, vector types, raw memory reinterpretation, and inline assembly constraints. A compiler change in vector element layout, register constraints, or Altivec syntax could affect builds or output.

The code has manual little-endian adjustments in multiple paths. Any new driver must be careful to place and read scalar VSX operands from the correct doubleword.

Some clearing loops increment pointers oddly, for example `pv+=idx` in `do_load_test()` and `do_store_test()` rather than a simple `pv++`. That may be harmless for the current small buffers because later operations overwrite relevant lanes, but it is fragile if reused.

Dynamic allocations for `fargs`, `spec_fargs`, and `test_name` are not checked for failure. The test sizes are small, but this remains a general robustness gap.

## Test/Build Signals

With `HAS_VSX`, successful execution prints headings for every row in `all_tests`, including VSX load/store, logic, move, permute, floating-point, and scalar conversion groups. On ppc64 builds, `ldbrx` and `popcntd` headings should also appear.

Important runtime signals are stable vector lane dumps, expected CR flags for `ftdiv` and VSX compares, correct handling of little-endian element placement, and absence of illegal-instruction failures for POWER7/VSX mnemonics.
