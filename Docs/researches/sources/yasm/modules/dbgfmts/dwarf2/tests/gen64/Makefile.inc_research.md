# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/gen64/Makefile.inc

## Purpose
This make fragment registers the 64-bit generated DWARF2 debug-format tests.

## Important APIs/data structures
It appends `modules/dbgfmts/dwarf2/tests/gen64/dwarf2_gen64_test.sh` to `TESTS`. It adds the script, `dwarf64_pathname.asm`, and the expected `dwarf64_pathname.hex` output to `EXTRA_DIST`.

## Control flow
When included by the aggregate DWARF2 tests fragment, this file contributes one shell test to the suite and marks its input and expected-output data for distribution.

## Dependencies
It depends on the common `out_test.sh` harness invoked by the shell script and on the expected hex file matching current DWARF2 output.

## Integration points
The registered test runs Yasm with `-f elf64 -g dwarf2`, so it exercises the DWARF2 module through normal assembler invocation rather than unit-level C APIs.

## Risks
Expected binary output is sensitive to current working directory, producer strings, path normalization, and line-table details. The implementation mitigates producer variability with `YASM_TEST_SUITE`, but path-related tests still need stable inputs.

## Test/build signals
The direct signal is that `dwarf2_gen64_test.sh` is discovered by `make check` and validates `dwarf64_pathname.asm` against its `.hex` fixture.
