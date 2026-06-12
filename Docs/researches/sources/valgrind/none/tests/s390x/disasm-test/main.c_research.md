# Research: sources/valgrind/none/tests/s390x/disasm-test/main.c

## Purpose
This file is the CLI driver and shared utility implementation for `disasm-test`. It selects opcodes, chooses whether to look for missed or unexpected specification exceptions, invokes test generation and verification, and manages temporary files.

## Important APIs/Data Structures
Global configuration includes `verbose`, `debug`, `gcc`, `objdump`, and `gcc_flags`. `main()` parses options such as `--run`, `--all`, `--spec-exc`, `--no-spec-exc`, `--exclude`, `--check-march`, and `--unit-test`. `run_opcode()` coordinates `generate_tests()` and `verify_spec_exceptions()`. Utility APIs include `error()`, `fatal()`, `mallock()`, `strsave()`, and `strnsave()`.

## Control Flow
The program parses command-line options, optionally checks GCC `-march` support, validates that exactly one execution mode is selected, initializes VEX through `vex_init()`, then runs selected or all opcodes. For specification-exception tests it expects every generated case to produce a specification exception; for non-exception tests it expects none. Unit-test mode delegates to `run_unit_tests()`.

## Dependencies
It depends on standard C/POSIX headers, `vex.h`, and `main.h`. It calls external functions implemented in other disasm-test files: opcode lookup, generation, verification, release, and VEX initialization.

## Integration Points
This is the top-level integration point between generated assembler tests, objdump parsing, VEX decoding/IR generation, and the Valgrind test harness. It also exposes command-line controls used by `.vgtest` metadata.

## Risks
Option parsing uses prefix matching via `CHECK_CLO`, so malformed longer options with valid prefixes may be accepted. `check_march_level()` and generation commands use `system()` with configured strings. Cleanup assumes generated files are named from opcode plus `se`/`no-se` suffix.

## Test/Build Signals
Return code `0` means no missed or unexpected specification exceptions for the selected mode. Return code `1` indicates false positives/negatives. `--check-march=ARCH` returns whether GCC accepts that architecture level.
