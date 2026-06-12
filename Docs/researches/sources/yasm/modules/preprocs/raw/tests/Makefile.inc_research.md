# Research: sources/yasm/modules/preprocs/raw/tests/Makefile.inc

## Purpose
Registers raw preprocessor tests and expected artifacts.

## Important APIs/Data Structures
Adds `rawpp_test.sh` to `TESTS` and distributes the script plus `longline.asm` and `longline.hex`.

## Control Flow
The parent raw module make fragment includes this file, adding the raw test harness to `make check`.

## Dependencies
Depends on the generic test harness and expected `.hex` artifact.

## Integration Points
Connects the raw preprocessor module to automated regression testing.

## Risks
If the expected artifact is not distributed, release test runs can fail. The suite currently covers only long-line behavior.

## Test/Build Signals
`make check` should invoke `modules/preprocs/raw/tests/rawpp_test.sh`.
