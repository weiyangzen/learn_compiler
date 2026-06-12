# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_AT.c

## Purpose

This file is a Valgrind PowerPC ISA 3.1 test program focused on accumulator-targeted Matrix-Multiply Assist style instructions and related accumulator moves. The `AT` suffix in the filename matches the tested accumulator target/register form. The real test body is compiled only with `HAS_ISA_3_1`; otherwise `main` prints `NO ISA 3.1 SUPPORT`.

The file contains many small inline assembly wrappers for `xxmfacc`, `xxmtacc`, `xxsetaccz`, `xvi*ger*`, `xvf*ger*`, `xvbf16*`, and prefixed `pmx*` variants. A single generic executor uses helper-provided form parsing and iterator setup to run those wrappers over controlled vector/accumulator inputs, then prints register and buffer results for expected-output comparison.

## Important APIs and Data Structures

- `current_cr` and `current_fpscr` are global status captures used by helpers and output routines.
- `current_test` holds the `test_list_t` entry currently being executed.
- `isa_3_1_helpers.h` supplies the test framework types, global vectors, iterator variables, debug flags, buffer/register setup, form parsing, and table builders used by this file.
- Each `test_*` wrapper is a no-argument function containing exactly one inline assembly instruction or one fixed-immediate variant. Vector source operands are usually `vec_xa` and `vec_xb` with `wa` constraints; accumulator operands are hard-coded to accumulator register `4` in the assembly string.
- `testgroup_generic[]` is the central sentinel-terminated instruction table. Each row includes the wrapper, display name, operand form string such as `AT,XA,XB`, `AT,XA,XB,XMSK,YMSK,PMSK`, `AS`, or `AT`, and for some rows an additional bitmask controlling helper behavior.
- `test_count`, `skip_count`, and `setup_only` control how many instruction table entries run, where execution starts, and whether the actual instruction is executed.
- `mybuf`, `mykillhandler()`, and `mysegvhandler()` implement optional `setjmp`/`longjmp` recovery from `SIGILL` and `SIGSEGV`.

## Control Flow

`main` parses command-line options, calls the helper prologue and table builders, optionally dumps helper tables, and calls `do_tests()`. Iteration-limiting options include `-a`, `-b`, `-c`, `-n`, `-r`, and `-s`. Debug/development options include `-d`, `-f`, `-j`, `-m`, `-p`, and `-z` for table dumping, setup-only mode, signal recovery, VRM override, prefix override, and MC override.

`do_tests()` installs signal handlers when `enable_setjmp` is set, then walks `testgroup_generic[]`. It duplicates the row's operand-form string, assigns `current_test`, applies `skip_count`/`test_count`, and invokes `testfunction_generic()` for each selected instruction. At the end it prints a count of tested instruction groups.

`testfunction_generic()` handles all instruction variations. It asks helpers to parse the form with `identify_form_components()`, display debug form data, set up iterator ranges, initialize a result buffer, and then run nested loops over the helper iterator variables `vrai`, `vrbi`, `vrci`, and `vrmi`. For each iteration it applies override macros, initializes target and source registers, prints the instruction name and register header, optionally executes the wrapper with signal recovery, prints the register footer and result buffer, and emits a newline.

The wrappers themselves do not contain validation logic. They are intentionally small so operand variation and result printing remain centralized in helpers and the generic executor.

## Dependencies

The file requires a PowerPC 64-bit build environment with ISA 3.1 assembler support and Altivec/VSX support. The header documents a representative build command using `gcc -Winline -Wall -g -O -mregnames -maltivec -m64`.

The local dependency `isa_3_1_helpers.h` is essential and provides most framework state: `test_list_t`, `test_func_t`, `test_group_t`, vector globals such as `vec_xa` and `vec_xb`, iterator bounds and increments, override flags, `generic_prologue()`, `build_vsx_table()`, `build_args_table()`, `build_float_vsx_tables()`, register initialization, buffer printing, and debug dump helpers.

Standard dependencies are `stdio.h`, `stdint.h`, `assert.h`, `stdlib.h`, `string.h`, `unistd.h`, `altivec.h`, `malloc.h`, `signal.h`, and `setjmp.h`.

## Integration Points

This test integrates with Valgrind's PPC ISA 3.1 coverage by stressing newer accumulator and MMA instruction decoders/emulators. The expected-output contract is the printed instruction/register/buffer trace. Because some instructions may be illegal on a given processor or emulator state, optional `-j` signal recovery lets developers continue through problematic cases during investigation.

The file's main extension point is `testgroup_generic[]`: adding a new instruction requires adding a wrapper and a row with the correct operand form string so `isa_3_1_helpers.h` can derive iterator and register setup behavior. Prefix behavior and mask/register overrides are coordinated through helper globals such as `prefix_override`, `vrm_override`, and `mc_override`.

The `HAS_ISA_3_1` guard allows build infrastructure to keep the source in the suite while producing a benign fallback binary on unsupported configurations.

## Risks

- The test is dominated by hard-coded assembly forms and accumulator register numbers. A mismatch between assembler syntax, ISA level, and helper expectations will fail at build time or produce misleading output.
- Most semantic knowledge lives in `isa_3_1_helpers.h`; this file assumes helper form parsing and register initialization match every row in `testgroup_generic[]`.
- `cur_form` is allocated with `strdup()` for every selected row and is not freed. This is acceptable for short test runs but is still a leak.
- Signal recovery uses `longjmp` from signal handlers. It is useful for development but can skip cleanup and may leave architectural or helper state partially updated for the next iteration.
- The `usage()` text lists `-c` twice with different descriptions; in the actual getopt string `-c` limits c-iterations, while `-n` limits test count.
- Some table rows include an extra bitmask initializer while others omit it. This depends on the exact `test_list_t` layout in the helper header; future struct changes must preserve initializer compatibility.
- The nested generic loops can produce large output. Limiting flags are important for local diagnosis and for keeping expected-output updates reviewable.

## Test/Build Signals

On unsupported builds, the expected signal is `NO ISA 3.1 SUPPORT`. On supported builds, successful compilation requires ISA 3.1 MMA/accumulator mnemonics, Altivec vector constraints, and the helper header definitions.

Runtime health signals include table-builder completion, stable per-instruction traces, no unexpected `signal tripped. (FIXME)` lines unless signal recovery is intentionally being used to explore unsupported instructions, and the final `All done. Tested ... different instruction groups` summary. In Valgrind regression use, output diffs against the expected trace are the main test signal.
