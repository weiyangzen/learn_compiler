# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/passwin64/dwarf2_passwin64_test.sh

## Purpose
This shell script is the test driver for the DWARF2 passwin64 fixture. It runs the shared output-comparison harness using Win64 object format, GAS parser mode, and DWARF2 debug generation.

## Important APIs/Data Structures
The only interface is the `out_test.sh` invocation: test name `dwarf2_passwin64_test`, fixture directory `modules/dbgfmts/dwarf2/tests/passwin64`, description `dwarf2 dbgfmt passwin64`, assembler options `-f win64 -p gas -g dwarf2`, and output suffix `.o`.

## Control Flow
The script starts under `/bin/sh`, calls `${srcdir}/out_test.sh` with fixed arguments, and exits with that command's status. There is no branching inside the script.

## Dependencies
It depends on `srcdir` being set by the test environment, the shared `out_test.sh` helper, Yasm support for `-f win64`, GAS parser syntax, and DWARF2 debug output.

## Integration Points
The script is registered by the local `Makefile.inc` and becomes the executable test entry for `make check`. It binds the assembly fixture and expected `.hex`/`.errwarn` outputs to the common harness.

## Risks
The test is sensitive to option order and output suffix. If the win64 object format is disabled or excluded from a build configuration, the test cannot provide a meaningful comparison.

## Test/Build Signals
Success is an exit status of zero from `out_test.sh`. Failure points to assembler errors, warning mismatches, or object-byte mismatches for the passwin64 DWARF2 fixture.
