# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_Misc.c

## Purpose
Exercises a small miscellaneous PowerPC ISA 3.1 instruction set inside Valgrind's `none/tests/ppc64` regression suite. The covered operations are `vcmpsq`, `vcmpuq`, and `xvtlsbb`, all focused on condition-register-producing vector or VSX behavior rather than normal value-producing stores.

## Important APIs/Data Structures
- `test_vcmpsq`, `test_vcmpuq`, and `test_xvtlsbb` are inline-assembly wrappers. They clear the condition register, execute the instruction, copy CR into `current_cr`, and clear CR again.
- `testgroup_generic` maps each wrapper to the printable instruction name and operand form string (`BF,VRA,VRB` or `BF,XB`).
- `current_cr`, `current_fpscr`, and `current_test` are the per-file globals consumed by `isa_3_1_helpers.h` and `test_isa_3_1_common.c`.
- Harness controls include `test_count`, `skip_count`, `setup_only`, `enable_setjmp`, `vrm_override`, `mc_override`, and `prefix_override`.

## Control Flow
`main` parses harness options, initializes common input tables with `generic_prologue`, `build_vsx_table`, `build_args_table`, and `build_float_vsx_tables`, optionally dumps tables, then enters `do_tests`. `do_tests` walks `testgroup_generic`, copies each form with `strdup`, stores the active `current_test`, honors skip/count filters, and invokes `testfunction_generic`. The generic function identifies form components, sets iterator bounds, initializes the buffer and register operands, prints pre-instruction state, optionally executes the instruction under `setjmp` protection, and prints the CR/result state.

## Dependencies
- Compiles only when `HAS_ISA_3_1` is defined; otherwise `main` prints `NO ISA 3.1 SUPPORT`.
- Uses `isa_3_1_helpers.h`, which pulls in common register declarations, macros such as `SET_CR_ZERO` and `GET_CR`, iterator helpers, and output functions backed by `test_isa_3_1_common.c`.
- Requires PPC64 compiler support for `-mregnames`, AltiVec/VSX operands, and ISA 3.1 mnemonics.
- Uses standard C headers for CLI parsing, signal handling, `setjmp`, allocation, and vector types.

## Integration Points
- Integrated as a Valgrind expected-output test through sibling `.vgtest`, `.stdout.exp`, and `.stderr.exp` files for the same basename.
- Shares the ISA 3.1 harness contract with the RT/VRT/XT/R1 files: form strings drive register initialization and output formatting.
- The CR capture is intentionally immediate after instruction execution so later harness comparisons and printing cannot disturb the result.

## Risks
- The duplicated `-c` meaning in usage text and getopt handling can confuse manual runs, though the parser uses `-c` only for the c-iterator limit.
- `strdup` results are not freed; this is acceptable for a short regression executable but relevant if reused as a long-running harness.
- Correctness is sensitive to CR bit numbering and compiler inline-assembly constraints for vector and VSX operands.
- Without `-j`, an unsupported instruction or bad decode exits through `SIGILL`/`SIGSEGV` instead of printing a recoverable marker.

## Test/Build Signals
- A successful ISA 3.1 run prints one block per instruction/iteration and ends with `All done. Tested ... different instruction groups`.
- Unsupported builds print `NO ISA 3.1 SUPPORT` and return zero.
- Expected-output files for this basename are the primary regression oracle; build comments indicate a 64-bit GCC invocation with `-Winline -Wall -g -O -mregnames -maltivec -m64`.
