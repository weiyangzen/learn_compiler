# Research: sources/yasm/modules/preprocs/nasm/tests/nasmpp_test.sh

## Purpose
Runs the NASM preprocessor regression suite through the shared output-test harness.

## Important APIs/Data Structures
Invokes `${srcdir}/out_test.sh` with test name `nasmpp_test`, fixture directory, description `nasm preproc`, assembler options `-f bin`, and no extra suffix argument.

## Control Flow
The script delegates all discovery, execution, and comparison to `out_test.sh`, then exits with that status.

## Dependencies
Depends on `${srcdir}` being set by the test environment, `out_test.sh` existing, and a built `yasm` executable available as expected by the harness.

## Integration Points
Registered in `sources/yasm/modules/preprocs/nasm/tests/Makefile.inc` as a test entry.

## Risks
Because it is only a thin wrapper, most behavior depends on the shared harness. Option changes here affect every NASM fixture.

## Test/Build Signals
An exit status of zero indicates all NASM preprocessor fixtures matched their expected `.hex` or `.errwarn` outputs.
