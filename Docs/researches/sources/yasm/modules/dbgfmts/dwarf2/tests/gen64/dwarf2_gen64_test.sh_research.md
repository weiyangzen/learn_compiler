# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/gen64/dwarf2_gen64_test.sh

## Purpose
`dwarf2_gen64_test.sh` runs the 64-bit generated DWARF2 debug-output test group.

## Important APIs/data structures
The script invokes `${srcdir}/out_test.sh` with suite id `dwarf2_gen64_test`, test directory `modules/dbgfmts/dwarf2/tests/gen64`, description `dwarf2 dbgfmt gen64`, assembler options `-f elf64 -g dwarf2`, and output suffix `.o`.

## Control flow
The script delegates all work to `out_test.sh` and exits with that command's status. The harness is expected to assemble inputs in the directory and compare output against expected hex fixtures.

## Dependencies
It depends on `srcdir` being set by the test environment, `out_test.sh` being executable, and a built Yasm binary available to the harness.

## Integration points
This test reaches the DWARF2 module through Yasm command-line options, driving line-map-based debug generation for 64-bit ELF output.

## Risks
Because the script is a thin wrapper, incorrect arguments silently point the harness at the wrong directory or mode. The `-g dwarf2` option exercises automatic line generation when source `.file` directives are absent.

## Test/build signals
A zero exit status indicates the gen64 DWARF2 object output matches expected fixtures. Nonzero status should be treated as a generated-debug regression or harness failure.
