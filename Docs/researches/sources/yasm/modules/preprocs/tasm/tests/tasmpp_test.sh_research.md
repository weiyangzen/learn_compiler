# Research: sources/yasm/modules/preprocs/tasm/tests/tasmpp_test.sh

## Purpose
Runs TASM preprocessor compatibility fixtures through the shared output-test harness.

## Important APIs/Data Structures
Invokes `${srcdir}/out_test.sh` with test name `tasmpp_test`, fixture directory, description `tasm preproc`, and options `-f bin -p tasm`.

## Control Flow
The script delegates to `out_test.sh`, then exits with the harness status.

## Dependencies
Depends on `${srcdir}`, `out_test.sh`, and a Yasm binary with the TASM preprocessor module registered.

## Integration Points
Registered in the TASM tests make fragment and targets the TASM wrapper around the NASM preprocessor.

## Risks
The test command must use `-p tasm`; otherwise fixtures would run under normal preprocessing and miss compatibility behavior.

## Test/Build Signals
Zero exit status means TASM fixtures matched expected outputs.
