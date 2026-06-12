# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/pass64/dwarf2_pass64_test.sh

## Purpose
`dwarf2_pass64_test.sh` runs the 64-bit DWARF2 pass-through test group.

## Important APIs/data structures
The script invokes `${srcdir}/out_test.sh` with suite id `dwarf2_pass64_test`, directory `modules/dbgfmts/dwarf2/tests/pass64`, description `dwarf2 dbgfmt pass64`, options `-f elf64 -p gas -g dwarf2`, and output suffix `.o`.

## Control flow
It delegates to the common output-comparison harness and exits with the harness status. The options select 64-bit ELF, GAS parser syntax, and DWARF2 debug format.

## Dependencies
It depends on the test harness, `srcdir`, the built assembler, 64-bit ELF support, and expected output files for the pass64 inputs.

## Integration points
The script drives `.file`/`.loc` directive parsing and DWARF2 output decisions through the normal command-line assembler path.

## Risks
The script has no internal checks, so all reliability depends on the common harness and correctly named fixture files. Parser or output option changes must be reflected here.

## Test/build signals
A zero exit status indicates all pass64 DWARF2 fixture comparisons succeeded.
