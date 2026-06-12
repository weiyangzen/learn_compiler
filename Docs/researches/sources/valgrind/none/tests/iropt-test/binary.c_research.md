# Research: sources/valgrind/none/tests/iropt-test/binary.c

## Purpose
Implements binary VEX IR operation tests, including random, selected, and shift-specific value generation and expected-result checking.

## Important APIs/Data Structures
Important local APIs/data structures include functions `test_binary_op`, `run_selected_tests`, `run_random_tests`, `run_shift_tests`, `run_tests`, `get_expected_value`, `is_shift_op`, `ok_to_run`. Includes are `stdio.h`, `stdint.h`, `vtest.h`. The code directly exercises library/syscall APIs such as `free`, `printf`. It depends on `vtest.h` definitions for `test_data_t`, `irop_t`, `value_t`, and VEX IR type metadata.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `stdio.h`, `stdint.h`, `vtest.h`, and Valgrind none-test `.vgtest` metadata outside this source file. It integrates with Valgrind VEX headers and generated IR operation tables.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail. Within `iropt-test`, this file cooperates with sibling modules to generate values, execute Valgrind-translated IR, and compare expected results.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool. For IR optimization tests, pass/fail depends on selected and random operation results matching the harness-computed expected values.
