# Research: sources/valgrind/none/tests/iropt-test/main.c

## Purpose
Command-line driver for the VEX IR optimization test harness, loading irop metadata and dispatching unary or binary test execution.

## Important APIs/Data Structures
Important local APIs/data structures include functions `main`, `check_irops_table`, `new_test_data`, `is_enabled`. Includes are `assert.h`, `stdio.h`, `stdlib.h`, `string.h`, `valgrind.h`, `vtest.h`, `irops.tab`. Macros include `MIN_POWER_ISA`. The code directly exercises library/syscall APIs such as `malloc`, `free`, `printf`, `fprintf`. It depends on `vtest.h` definitions for `test_data_t`, `irop_t`, `value_t`, and VEX IR type metadata.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `assert.h`, `stdio.h`, `stdlib.h`, `string.h`, `valgrind.h`, `vtest.h`, `irops.tab`, and Valgrind none-test `.vgtest` metadata outside this source file. It integrates with Valgrind VEX headers and generated IR operation tables.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail. Within `iropt-test`, this file cooperates with sibling modules to generate values, execute Valgrind-translated IR, and compare expected results.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool. For IR optimization tests, pass/fail depends on selected and random operation results matching the harness-computed expected values.
