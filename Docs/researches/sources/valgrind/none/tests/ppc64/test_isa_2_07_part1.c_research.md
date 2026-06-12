# Research: sources/valgrind/none/tests/ppc64/test_isa_2_07_part1.c

## Purpose

This file is a PowerPC ISA 2.07 instruction regression test driver based on the older `jm-insns` style harness. When `HAS_ISA_2_07` is defined, it exercises new ISA 2.07 integer, floating-point, Altivec, VSR move, quadword load/store, SHA, BCD, crypto, popcount/count-leading-zero, doubleword integer, and quadword arithmetic instructions. If the feature macro is absent, `main()` prints `NO ISA 2.07 SUPPORT`.

## Important APIs/Data Structures

- The guarded internal test header defines `HWord_t`, `Word_t`, register-bound globals, CR/XER/FPSCR helpers, vector globals, `test_t`, `test_table_t`, and `test_loop_t`.
- `enum test_flags` encodes argument shape, instruction type, instruction family, and CR behavior in bit fields used by `do_tests()`.
- `special_t` and `special_move_ops[]` describe VSR/GPR/FPR move patterns such as `mfvsrd`, `mfvsrwz`, `mtvsrd`, `mtvsrwz`, `mtvsrwa`, and related register transfers.
- `tests_*` arrays group inline-assembly wrappers by instruction family: quadword load/store, floating merge, Altivec doubleword arithmetic/compare, word-to-doubleword result operations, SHA, BCD, quadword arithmetic, logical/crypto operations, and doubleword-to-integer saturation.
- `vdargs`, `vdargs_x`, `vwargs`, `vbcd_args`, and `fargs` are generated operand tables for vector doubleword, extra vector data, vector word, BCD, and floating-point tests.
- `insn_sel_flags_t` stores command-line selection state for argument counts, instruction type, family, and CR filtering.
- `altivec_loops[]`, `int_loops[]`, and `float_loops[]` map encoded argument shapes to harness functions.

## Control Flow

`main()` initializes selection flags, parses `-i`, `-f`, `-a`, `-A`, `-v`, and `-h`, builds vector argument tables, optionally builds floating arguments, and calls `do_tests()`.

`do_tests()` walks `all_tests[]`. For each group it decodes number-of-arguments, type, and family bits; applies command-line filters; selects the appropriate loop table; optionally allocates reservation memory for integer load/store reservation tests; and runs each `test_t` entry whose name passes the filter check. The selected loop prepares operands, resets architectural state when needed, invokes the tiny inline-assembly wrapper, and prints operands/results/flags.

The instruction wrappers themselves are intentionally small static functions containing the exact mnemonic under test, while the shared loop functions handle repeated data coverage and output formatting.

## Dependencies

The file depends on `config.h`, `<altivec.h>`, standard C headers, `<unistd.h>` for `getopt`, GCC PowerPC inline assembly, and project-local Valgrind test helpers `tests/sys_mman.h` and `tests/malloc.h` for memory mapping/aligned allocation. It also depends on `HAS_ISA_2_07`, `VGP_ppc64le_linux`, and `__powerpc64__` feature macros.

## Integration Points

This source integrates with Valgrind's PPC64 `none` tests as a command-line-selectable executable. The family flags let test runners choose integer (`-i`), floating-point (`-f`), Altivec/VSR (`-a`), or all (`-A`) coverage. Stdout ends with `All done. Tested N different instructions`, which is a useful aggregate signal for expected-output comparison.

The file imports Valgrind test allocation helpers, uses feature gates for ISA availability, and handles endianness in vector argument packing and output interpretation. The top comment documents direct 32-bit and 64-bit GCC command shapes with `-mregnames`, `-maltivec`, and `-m32`/`-m64`.

## Risks

- The flag encoding is dense; incorrect `PPC_*` bits can silently select the wrong loop or skip a group.
- Several loop table entries are NULL placeholders, so adding groups without matching loop support can produce no coverage.
- The filter parameter exists but is never populated by current option parsing, limiting fine-grained selection despite `check_filter()` and `check_name()`.
- Inline assembly constraints, register allocation, and callee-save assumptions are architecture- and compiler-sensitive.
- Endian-specific vector layout and quadword memory reservation behavior are manually implemented.

## Test/Build Signals

Build signals include successful compilation with `HAS_ISA_2_07`, Altivec support, and the Valgrind test helper headers. Runtime signals include successful execution with `-A`, nonzero instruction count in the final summary, correct family-specific output under `-i`, `-f`, and `-a`, and `NO ISA 2.07 SUPPORT` when built without the feature macro.
