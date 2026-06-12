# Research: sources/valgrind/none/tests/ppc32/test_isa_2_07_part1.c

## Purpose

`test_isa_2_07_part1.c` is a table-driven Valgrind regression test for Power ISA 2.07 integer, floating-point, AltiVec, VSX move, quadword load/store, crypto, SHA, BCD, and doubleword-vector instructions. It is based on the older `jm-insns.c` test structure and prints instruction-by-instruction traces for Valgrind decoder and execution validation.

## Important APIs and Data Structures

- Build guard: full logic is compiled under `HAS_ISA_2_07`; otherwise `main()` prints `NO ISA 2.07 SUPPORT`.
- Type and state helpers: `HWord_t`, `Word_t`, fixed register variables, `SET_CR`, `SET_XER`, `GET_CR`, `GET_XER`, `SET_FPSCR_ZERO`, and vector globals such as `vec_out`, `vec_inA`, `vec_inB`, and `vec_inC`.
- Test descriptors: `test_t` pairs an instruction wrapper with a mnemonic, while `test_table_t` groups descriptor arrays with a name and encoded flags.
- Selection flags: `PPC_NB_ARGS`, `PPC_TYPE`, `PPC_FAMILY`, `PPC_CR`, and related enum values encode argument count, instruction family, and result behavior.
- Loop dispatch tables: `altivec_loops`, `int_loops`, and `float_loops` map selected flag combinations to category runners.
- Data builders include `build_vdargs_table()`, `build_vwargs_table()`, `build_vargs_table()`, and `build_fargs_table()`.

## Control Flow

`main()` initializes instruction-selection flags, parses `-i`, `-f`, `-a`, `-A`, `-v`, and `-h`, builds vector argument tables, optionally builds floating arguments, and calls `do_tests()`. `do_tests()` scans `all_tests`, filters each group by argument count, type, family, and CR-update requirements, chooses the correct loop implementation, and invokes each matching instruction wrapper.

The loop implementations set up input registers, vectors, memory reservation buffers, or floating arguments; reset CR/XER/FPSCR where needed; call the wrapper containing a single assembly instruction; then print register, vector, memory, or condition-code results. The file covers load/store quadword forms, VSR moves, doubleword AltiVec arithmetic and comparisons, integer word-to-doubleword results, SHA/BCD helpers, quadword arithmetic, and selected floating arithmetic.

## Dependencies

The source depends on Power ISA 2.07 assembler support, AltiVec/VSX headers, GNU inline assembly, `tests/sys_mman.h`, `tests/malloc.h` for `memalign16`, `config.h`, libc, and `getopt()`. PPC32/PPC64 and endianness defines affect register width, lane ordering, and which instructions are compiled.

## Integration Points

This file is integrated into Valgrind's PPC32 `none` tests and provides expected stdout for many ISA 2.07 instruction translations. Its `jm-insns`-style command-line flags allow narrower test runs by integer, floating, or AltiVec family, and its generated output is designed for comparison against `.stdout.exp` files in the test harness.

## Risks

The encoded flag constants are dense; a wrong family/type/argument flag can dispatch an instruction through an incompatible loop. Inline assembly wrappers depend on exact operand constraints and target assembler syntax. Load/store reservation tests require aligned memory and correct 32-bit versus 64-bit behavior. Crypto, BCD, and SHA vector instructions can have implementation-specific availability, so build guards must match configure-time feature detection.

## Test and Build Signals

Build signals are successful `HAS_ISA_2_07` PPC compilation with AltiVec enabled and correct include paths for Valgrind test helpers. Runtime signals include `All done. Tested N different instructions`, stable per-instruction traces for selected families, correct `NO ISA 2.07 SUPPORT` output when unsupported, and useful verbose selection output when `-v` is passed.
