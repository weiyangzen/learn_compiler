# Research: sources/valgrind/none/tests/ppc64/jm-insns.c

## Purpose

`jm-insns.c` is a broad ppc/ppc64 instruction regression generator derived from QEMU PowerPC CPU-emulation tests and adapted for Valgrind. It defines many one-instruction wrapper functions, constructs operand tables, optionally patches immediate fields into executable instruction copies, runs selected instruction families, and prints deterministic argument/result/flag lines for comparison by the test harness.

## Important APIs and Data Structures

- `HWord_t` maps to a host-sized unsigned word: 32-bit on non-ppc64 and 64-bit on ppc64.
- Fixed register variables `r14` through `r17` and `f14` through `f17` provide predictable operand and result registers for generated tests.
- `test_func_t`, `test_t`, `test_table_t`, and `test_loop_t` form the core dispatch model: instruction wrappers are grouped into named tables with encoded flags and executed by family-specific loop functions.
- `enum test_flags` encodes argument shape, instruction type, instruction family, CR-update behavior, and XER carry behavior.
- `ASSEMBLY_FUNC()` abstracts ppc32, ppc64 big-endian function descriptors, and ppc64 little-endian direct symbols for assembly-defined wrappers.
- `get_rwx_area()` returns a writable/executable page filled with trap instructions for patched instruction snippets.
- Large `tests_*` arrays group integer, logical, compare, load/store, floating-point, AltiVec, miscellaneous, and PPC405 instruction wrappers.
- `special_t` maps instruction names with unusual immediate layouts to specialized callback functions.
- `insn_sel_flags_t` stores command-line-selected argument counts, types, families, CR behavior, and specialty families.

## Control Flow

`main()` initializes default selection flags for the simplified command-line mode, parses options such as `-i`, `-l`, `-c`, `-L`, `-f`, `-a`, `-m`, `-s`, `-M`, and `-A`, builds integer, floating, immediate, and optional vector argument tables, then calls `do_tests()`. `do_tests()` scans `all_tests`, filters each table by argument count, type, family, and CR-update selection, chooses the correct loop array for the family, and invokes the selected loop for every matching instruction wrapper.

Each loop sets up source registers, clears CR/XER/FPSCR or vector status as needed, calls the instruction wrapper, captures result registers and flags, and prints them. Immediate-form tests copy the wrapper into the RWX page and patch immediate fields before each call. Special instruction handlers cover unusual encodings such as rotate/mask, SPR moves, CR moves, vector conversion immediates, and cache hints.

## Dependencies

The file depends on ppc inline assembly, GNU register variables, `mmap()` with execute permission via `tests/sys_mman.h`, Valgrind's `tests/malloc.h` for aligned allocation helpers, `opcodes.h` for hand-assembled cache-prefetch encodings, `config.h` feature defines, and optional `<altivec.h>`. It assumes PowerPC instruction width is 32 bits for patching. `Makefile.am` builds it with `-mregnames`, optimization/debug flags, 64-bit mode, optional AltiVec flags, and `-Wl,-z,norelro`.

## Integration Points

`Makefile.am` builds `jm-insns` and distributes several `.vgtest` entries that run the same binary with different option subsets. The file is therefore a shared executable for integer, floating-point, vector, miscellaneous, shift-algebraic, and SPR-oriented regression suites. It integrates with `opcodes.h` for assembler-stable instruction emission and with Valgrind expected-output comparisons through its formatted stdout.

## Risks

The file is intentionally sensitive to register allocation and calling conventions; its own comments warn that some patching helpers must be inlined to avoid corrupting reserved registers. Executable writable memory may be restricted by platform policy. Immediate patching relies on exact instruction layouts and 32-bit instruction size. Floating-point and vector tests include masks for known nondeterministic or implementation-specific NaN, zero, and estimate-instruction bits; changing formatting or masks can create false regressions. Feature gating must match the compiler and CPU support or unsupported instructions can fail at build or runtime.

## Test/Build Signals

Build signals include successful compilation with ppc64 register names, optional AltiVec support when enabled, and no assembler rejection of instruction wrappers. Runtime success ends with `All done. Tested N different instructions` for the selected option set and produces stable stdout for the harness. Failures usually appear as illegal instructions, patched-code crashes, mismatched register/flag output, or feature-disabled messages for families not available on the host.
