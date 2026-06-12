# Research: sources/yasm/modules/preprocs/raw/tests/rawpp_test.sh

## Purpose
Runs the raw preprocessor regression tests through the shared output-test harness.

## Important APIs/Data Structures
Invokes `${srcdir}/out_test.sh` with name `rawpp_test`, raw fixture directory, description `raw preproc`, and options `-f bin -r raw`.

## Control Flow
The script delegates execution and comparison to `out_test.sh` and exits with that status.

## Dependencies
Depends on `${srcdir}`, `out_test.sh`, and a built Yasm binary with raw preprocessor support.

## Integration Points
Registered by `raw/tests/Makefile.inc`.

## Risks
Changing the `-r raw` option would stop testing the intended module. The wrapper assumes the shared harness knows how to compare `.hex` outputs.

## Test/Build Signals
Zero exit status means all raw preprocessor fixtures passed.
