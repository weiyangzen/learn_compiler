# Research: sources/valgrind/none/tests/ppc32/test_dfp1.c

## Purpose

`test_dfp1.c` is a Valgrind none-test for PowerPC decimal floating-point arithmetic and FPSCR movement behavior. When `HAS_DFP` is defined, it exercises DFP add, subtract, multiply, and divide instructions in both 64-bit decimal (`dadd`, `dsub`, `dmul`, `ddiv`) and 128-bit decimal (`daddq`, `dsubq`, `dmulq`, `ddivq`) forms. It also tests decimal rounding-mode effects and `mffs`/`mtfsf` behavior for binary and decimal floating-point rounding fields.

If `HAS_DFP` is not defined, the executable only prints `HAS_DFP not detected.`. This makes the file a build-time feature probe as well as an instruction semantics test.

## Important APIs/Data Structures

The file uses fixed global register variables `f14` through `f19` bound to PowerPC floating-point registers. Inline assembly test wrappers read inputs from `f14`/`f16`, use `f15`/`f17` as the high halves for quad precision, and write results to `f18`/`f19`.

Key macros are `SET_CR`, `SET_XER`, `GET_CR`, `GET_XER`, `SET_CR_XER_ZERO`, `SET_FPSCR_ZERO`, `GET_FPSCR`, and `SET_FPSCR_DRN`. These isolate condition register, XER, and FPSCR setup/inspection around the instruction under test.

`dfp64_vals` and `dfp128_vals` are raw hexadecimal test vectors covering finite values, very large and very small values, positive and negative zeros, NaNs, signaling NaNs, and infinities. `dfp_test_args_t` stores input index pairs. `dfp_test_t` binds a wrapper function, printable instruction name, argument table, precision, operator label, and CR support flag.

## Control Flow

`main()` walks `all_tests` and invokes three driver functions. `test_dfp_two_arg_ops()` iterates over `dfp_two_arg_tests`, loads raw decimal encodings into the fixed registers through `double` bit reinterpretation, clears FPSCR/CR/XER, invokes the instruction wrapper, and prints raw hexadecimal results. Each arithmetic group is run twice: normal opcode form and record-form opcode with a trailing dot, controlled by the global `do_dot`.

`test_rounding_modes()` directly edits FPSCR decimal rounding mode bits, runs repeated `dmul` cases, and increments one operand between rounds to increase chances that rounding modes diverge in visible output.

`test_move_toFrom_fpscr()` first verifies binary floating-point rounding mode bits and then decimal rounding mode bits by writing FPSCR via `mtfsf`, reading it back with `mffs`, masking the relevant bits, and printing yes/no comparisons against expected bit patterns.

## Dependencies

This file depends on PowerPC GCC-style inline assembly, PowerPC floating-point register names, and assembler support for DFP mnemonics. It includes only standard headers (`stdio.h`, `stdlib.h`, `stdint.h`) but is meaningful only on targets where `HAS_DFP` is configured.

It relies on Valgrind's build/test harness to supply the right compiler flags and expected-output comparison. No external helper file is included.

## Integration Points

The program integrates with the Valgrind none-test suite as a standalone executable that emits deterministic textual traces. Its output is intended to be compared against expected results for the target configuration.

Within the source, the important integration surface is the raw instruction wrapper table. Adding a new arithmetic instruction would mean adding a wrapper, adding a `dfp_test_t` row, and choosing appropriate `dfp_test_args_t` input pairs.

## Risks

The file reinterprets raw 64-bit values through `double *` casts. That is intentional for register loading, but it depends on compiler behavior and target ABI details. The fixed-register globals and inline assembly constraints also make this code non-portable outside the intended PowerPC test environment.

Quad operations assume adjacent floating-point registers for the high/low halves. Any compiler or ABI change affecting register allocation, decimal format handling, or assembler acceptance could break the test without changing C-level logic.

The `cr_supported` field is present but false for all arithmetic entries, so record-form CR reporting is not currently used even though record-form opcodes are executed.

## Test/Build Signals

Successful `HAS_DFP` builds should compile all DFP inline assembly and emit sections headed `Test DFP arithmetic instructions`, `Test DFP rounding modes`, and `Test move to/from FPSCR`. Non-DFP builds should compile the fallback path and print only `HAS_DFP not detected.`.

Strong runtime signals are stable raw hexadecimal results for long and quad arithmetic, visible output for both dotted and non-dotted instruction variants, and `FPSCR ... == ...? yes` lines for supported rounding-mode transfers.
