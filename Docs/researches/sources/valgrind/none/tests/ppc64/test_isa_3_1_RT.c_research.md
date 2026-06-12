# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_RT.c

## Purpose
Provides broad ISA 3.1 coverage for integer-register-target instructions and prefixed non-relative load/store forms. It tests byte-reversal and bit-manipulation instructions (`brd`, `brh`, `brw`, `cfuged`, `pdepd`, `pextd`, `cntlzdm`, `cnttzdm`), prefixed scalar/quadword loads and stores, CR-bit-to-register instructions (`setbc`, `setbcr`, `setnbc`, `setnbcr`), and vector mask extraction/counting operations that return into GPRs.

## Important APIs/Data Structures
- Inline wrappers named `test_*` execute a single instruction variant and bind outputs to shared `rt`, `ra`, or buffer state.
- `testgroup_generic` is large and groups scalar bit operations, prefixed load/store displacement variants, CR-bit set instructions across several BI values, and vector mask instructions such as `vcntmb*`, `vextract*`, and `vgnb`.
- The shared globals `current_test`, `current_cr`, and `current_fpscr` provide the active form and register state to the helper code.
- Harness controls (`test_count`, `skip_count`, `setup_only`, signal handlers) mirror the other ISA 3.1 files.

## Control Flow
`main` initializes common vector, integer, and float argument tables before calling `do_tests`. `do_tests` iterates the table, stores `current_test`, and passes each form to `testfunction_generic`. The generic loop uses `identify_form_components` and `set_up_iterators` to decide which source values to try, initializes the buffer and registers, prints inputs, executes the inline wrapper, then prints GPR, CR, vector, and buffer outputs based on the parsed form.

## Dependencies
- Compiles only with `HAS_ISA_3_1`; fallback output is `NO ISA 3.1 SUPPORT`.
- Depends on `isa_3_1_helpers.h` and `test_isa_3_1_common.c` for register variables, CR helpers, buffer initialization, iterator setup, and pretty-printers.
- Requires PowerPC assembler/compiler support for ISA 3.1 prefixed instructions, vector mask instructions, and CR bit instructions.
- Uses libc/POSIX headers for command-line parsing and optional signal recovery.

## Integration Points
- The file is a central member of the ISA 3.1 Valgrind test family and shares the same CLI, expected-output style, and test table structure as `Misc`, `VRT`, and `XT`.
- Load/store tests integrate with the common result buffer so Valgrind memory-endianness and partial-store behavior can be compared against expected output.
- CR-bit tests depend on common CR initialization and printing to avoid harness code disturbing the condition register before capture.

## Risks
- The table's breadth means helper form parsing is a single point of failure: a form typo can initialize or print the wrong register class.
- Prefixed load/store tests are sensitive to address setup, alignment, endian behavior, and Valgrind's decode of prefixed opcodes.
- CR-bit instruction results depend on exact BI numbering and initial CR patterns.
- Large expected outputs are noisy; small formatting changes in shared helpers can affect many entries.

## Test/Build Signals
- A supported run prints each instruction/iteration and ends with `All done. Tested ... different instruction groups`.
- Unsupported builds print `NO ISA 3.1 SUPPORT`.
- Sibling `.stdout.exp` and `.stderr.exp` files provide the regression oracle for Valgrind `none` test execution.
