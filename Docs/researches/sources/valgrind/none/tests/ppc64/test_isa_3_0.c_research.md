# Research: sources/valgrind/none/tests/ppc64/test_isa_3_0.c

## Purpose

This file is a broad Valgrind none-test harness for IBM POWER ISA 3.0 instructions. It exercises integer, Altivec, VSX scalar/vector, quad-precision, decimal floating point, binary coded decimal, no-op, PC-immediate, and FPSCR-read/update instruction families. The test is active only when `HAS_ISA_3_00` is defined; otherwise it prints `NO ISA 3.00 SUPPORT`.

The file is intentionally table-driven. Individual `test_*` functions contain one inline assembly instruction or a small immediate-switch wrapper, while shared `testfunction_*` loops provide operand generation, processor-state setup, output formatting, and dispatch selection. Its observable behavior is printed text for Valgrind expected-output comparison.

## Important APIs and Data Structures

- `test_func_t` is the function pointer type for individual instruction wrappers.
- `test_list_t` pairs a wrapper function with its instruction name.
- `test_group_t` is the common executor signature used by the dispatch layer: instruction name, wrapper function, and group flags.
- `enum test_flags` encodes number of operands, instruction type, instruction family, and additional behavior flags such as `PPC_CR` and `PPC_XER_CA`.
- `test_group_table_t all_tests[]` is the central registry of instruction groups. Each row points at a `testgroup_*` list, a human-readable group name, and a flag combination used for command-line filtering and executor selection.
- Global register variables `r14` through `r17` and `f14`/`f15` bind test operands and results to specific PowerPC registers.
- Global vectors `vec_xa`, `vec_xb`, `vec_xc`, and `vec_xt` are reused across Altivec/VSX tests.
- `local_cr`, `local_fpscr`, and `local_xer` capture condition, floating-point status, and XER state immediately after tested instructions.
- Selection state is stored in `insn_sel_flags_t`, which mirrors the user-selectable argument count, type, family, and CR filters.
- The file depends heavily on tables and helper functions from `../ppc64/ppc64_helpers.h`, including operand builders such as `build_iargs_table()`, `build_vsx_table()`, `build_float_vsx_tables()`, decimal table builders, CR/FPSCR/XER dissection helpers, and memory buffer helpers.

## Control Flow

`main` initializes all selection flags, parses options, builds the operand tables, optionally dumps verbose table state, and calls `do_tests(flags)`. The family options are explicit: `-i`, `-a`, `-d`, `-q`, `-D`, `-B`, `-N`, `-P`, `-m`, and `-M` enable integer, Altivec, Altivec double, Altivec quad, DFP, BCD, no-op, PC-immediate, misc, and MFFS groups respectively. Verbosity is increased by `-v`.

`do_tests()` first optionally self-tests formatting helpers when verbosity is high. It then scans `all_tests`, filters each row by operand count, instruction type, instruction family, and CR behavior, selects the correct `testfunction_*` executor through nested switches, prints the group label, and invokes that executor for every instruction in the group's `test_list_t` array.

The low-level wrappers are organized by `testgroup_*` arrays. Examples include integer arithmetic (`modsw`, `moduw`, `modsd`, `modud`, `addex`), count trailing zero instructions, vector permutes, vector inserts/extracts, load/store length instructions, vector-scalar moves, DFP significance tests, BCD transforms, quad operations, half-precision conversions, and MFFS variants.

The executor functions specialize operand setup and output:

- Integer executors loop over `iargs`, load GPRs, clear CR or XER as needed, execute, then print GPR/CR/XER results.
- Vector executors loop over `vsxargs`, `vpcv`, or floating-point tables, load `vec_*` globals, execute, and print vector lanes plus CR/FPSCR details when relevant.
- Insert/extract and immediate executors drive global immediates such as `x_index` and `x_splat`; invalid insert/extract ranges are suppressed through `insert_extract_error`.
- Load/store executors initialize shared buffers, run loads/stores with fixed effective-address conventions, and print before/after buffer windows.
- BCD and decimal executors construct packed, zoned, national, and shift/truncate operands, decode signs, and normalize undefined overflow results.
- MFFS executors set up FPSCR-related inputs, execute FPSCR reads/updates, and dissect both returned and current FPSCR state.

## Dependencies

The file requires a 64-bit PowerPC compiler environment with ISA 3.0 instruction support, Altivec vector support, and inline assembly support for the tested mnemonics. Its header lists a typical build style: `gcc -Winline -Wall -g -O -mregnames -maltivec -m64`.

Local dependency `../ppc64/ppc64_helpers.h` is central. The file does not define the operand arrays, buffer helpers, CR/FPSCR macros, decimal tables, or dissection routines it uses; those are expected from the helper header and its included definitions.

Standard library dependencies include `stdio.h`, `stdint.h`, `assert.h`, `ctype.h`, `stdlib.h`, `string.h`, `unistd.h`, and `altivec.h`. `getopt` from `unistd.h` drives runtime selection.

## Integration Points

Within the Valgrind suite, this file is an ISA 3.0 coverage driver for the PowerPC frontend and VEX IR/emulation paths. Its output is designed for comparison rather than direct pass/fail assertions. The `HAS_ISA_3_00` gate lets build machinery compile a harmless fallback on unsupported targets.

The table-driven structure is also an extension point: adding an instruction generally means adding a wrapper, placing it in a suitable `testgroup_*`, and adding or reusing an `all_tests` row with flags that select an existing executor. Instructions with new operand semantics require a new `testfunction_*` and a corresponding family/type/argument dispatch branch.

Helper-table integration is significant. The test expects `build_iargs_table()`, `build_vsx_table()`, floating-point, char, packed decimal, national decimal, zoned decimal, and decimal shift builders to run before any executor uses their arrays. Verbose dump paths are useful for diagnosing helper-table changes that alter expected output.

## Risks

- The file is highly sensitive to compiler, assembler, and CPU feature availability. A toolchain that accepts the file but emits different instruction forms can invalidate results.
- Global register variables and inline assembly side effects rely on callee-save and clobber assumptions. Missing clobbers or optimizer changes can corrupt loop state, especially around CR-sensitive instructions.
- Dispatch correctness depends on `enum test_flags` values matching the masks and nested switch assumptions in `do_tests()`. A misclassified group may silently run under the wrong executor or be filtered out.
- Some tests normalize undefined or non-portable behavior, such as BCD overflow output and PC-immediate results. This stabilizes output but means those paths are not full semantic validators.
- Many executor decisions are based on string prefixes, for example BCD conversion type, half-precision conversion type, MFFS argument style, and load/store length behavior. Renaming display strings can change behavior.
- The test volume can be large because nested operand loops multiply quickly. Command-line filters are important for local debugging.
- A visible issue in the code is duplicated declaration of `volatile int x_shift`; compilers may accept this compatible tentative definition pattern, but it is a maintenance hazard.

## Test/Build Signals

A successful unsupported-target run prints `NO ISA 3.00 SUPPORT` and exits zero. A meaningful supported-target run requires `HAS_ISA_3_00`, ISA 3.0-capable assembler support, and helper tables successfully built before `do_tests()`.

Build signals include successful compilation with `-mregnames`, `-maltivec`, and `-m64`, plus no assembler errors for ISA 3.0 mnemonics. Runtime signals include selected group headers, `All done. Tested ...` summaries, stable hex/vector/CR/FPSCR output, and absence of executor `ERROR:` messages from unhandled flag combinations. Under Valgrind, expected-output comparison is the primary regression signal.
