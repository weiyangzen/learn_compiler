# Research: sources/yasm/modules/arch/lc3b/tests/lc3b_test.sh

## Purpose
`lc3b_test.sh` is the shell entry point for the LC-3b architecture test suite. It delegates to the shared Yasm `out_test.sh` harness with LC-3b-specific test naming, test directory, description, and assembler flags.

## Important APIs/Data Structures
- `${srcdir}` locates the source-tree test harness from the build environment.
- `out_test.sh` is the shared output-comparison driver.
- The suite identifier passed to the harness is `lc3b_test`.
- The test directory is `modules/arch/lc3b/tests`.
- The displayed test group is `lc3b arch`.
- The assembler options are `-a lc3b -f bin`, selecting the LC-3b architecture and raw binary output format.

## Control Flow
The script runs one command: `${srcdir}/out_test.sh lc3b_test modules/arch/lc3b/tests "lc3b arch" "-a lc3b -f bin" ""`. It immediately exits with the harness return code, preserving pass/fail status for the parent build or test runner.

## Dependencies
The script depends on `/bin/sh`, a valid `srcdir` environment variable, the shared `out_test.sh` helper, the LC-3b test inputs in `modules/arch/lc3b/tests`, and a built Yasm test environment capable of invoking the assembler with `-a lc3b -f bin`.

## Integration Points
This file connects LC-3b-specific assembly fixtures, including `lc3b-mp22NC.asm`, to the repository-wide output test convention. Build-system test targets can invoke this script without duplicating knowledge of LC-3b command-line flags or fixture paths.

## Risks
- If `srcdir` is unset or points at the wrong tree, the harness cannot be found.
- Any rename of the LC-3b tests directory or suite name must be mirrored here.
- The fixed `-f bin` format means tests cover raw binary output, not object formats or relocatable output behavior.
- The final empty argument is part of the harness calling convention; removing it may shift expected parameters.

## Test/Build Signals
A passing signal is exit status 0 from `lc3b_test.sh` under the normal test driver. Failures usually indicate a missing harness, misconfigured `srcdir`, unavailable LC-3b architecture support, assembler failure for one of the fixtures, or output mismatches detected by `out_test.sh`.
