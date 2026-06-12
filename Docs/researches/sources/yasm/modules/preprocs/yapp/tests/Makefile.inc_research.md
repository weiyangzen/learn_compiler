# Research: sources/yasm/modules/preprocs/yapp/tests/Makefile.inc

## Purpose
Registers YAPP preprocessor tests, expected preprocessed outputs, and the shell harness.

## Important APIs/Data Structures
Adds `yapp_test.sh` to `TESTS` and distributes `.asm` fixtures with paired `.pre` expected outputs, plus the test make fragment itself.

## Control Flow
The parent YAPP make fragment includes this file, making the YAPP harness part of `make check`.

## Dependencies
Depends on a built `yasm`, the `yapp` preprocessor module, and fixture `.pre` files.

## Integration Points
Feeds the YAPP-specific `-e -r yapp` preprocessing tests used by `yapp_test.sh`.

## Risks
The test suite compares whitespace-insensitively, so it may not catch formatting-only output differences. Adding new fixtures requires both `.asm` and expected output artifacts.

## Test/Build Signals
`make check` invokes `modules/preprocs/yapp/tests/yapp_test.sh`.
