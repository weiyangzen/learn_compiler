# Research: sources/yasm/modules/preprocs/tasm/tests/Makefile.inc

## Purpose
Registers TASM preprocessor compatibility fixtures and expected output files.

## Important APIs/Data Structures
Adds `tasmpp_test.sh` to `TESTS` and distributes two `.asm` fixtures with paired `.hex` outputs.

## Control Flow
The parent TASM make fragment includes this file, making the shell harness part of automated tests.

## Dependencies
Depends on the shared output-test harness and the TASM preprocessor module keyword.

## Integration Points
Exercises TASM-specific behavior in the NASM preprocessor implementation via `-p tasm`.

## Risks
Coverage is narrow and focused on comment handling; other TASM directives may not be represented here.

## Test/Build Signals
`make check` runs `modules/preprocs/tasm/tests/tasmpp_test.sh`.
