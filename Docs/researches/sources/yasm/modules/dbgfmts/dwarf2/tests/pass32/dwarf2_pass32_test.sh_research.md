# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/pass32/dwarf2_pass32_test.sh

## Purpose
`dwarf2_pass32_test.sh` runs the 32-bit DWARF2 pass-through and parser validation tests.

## Important APIs/data structures
The script delegates to `${srcdir}/out_test.sh` with suite id `dwarf2_pass32_test`, directory `modules/dbgfmts/dwarf2/tests/pass32`, description `dwarf2 dbgfmt pass32`, options `-f elf -p gas -g dwarf2`, and suffix `.o`.

## Control flow
The script runs the shared harness and exits with the harness status. The `-p gas` option is important because the input files use GAS-style directives and syntax.

## Dependencies
It depends on `srcdir`, `out_test.sh`, a built Yasm binary, GAS parser support, 32-bit ELF output support, and matching `.hex`/`.errwarn` fixtures.

## Integration points
This wrapper drives the DWARF2 directive parsers and generator through the full assembler pipeline rather than isolated functions.

## Risks
The thin wrapper offers no local validation. Any change to harness argument ordering, parser option spelling, or directory layout can cause broad test failures.

## Test/build signals
A zero exit status means the pass32 DWARF2 tests match expected diagnostics and object output under GAS parser mode.
