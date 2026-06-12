# Research: sources/yasm/modules/preprocs/nasm/tests/macroeof-err.asm

## Purpose
Checks that an unterminated `%macro` at end of file is diagnosed cleanly.

## Important APIs/Data Structures
Uses a single `%macro foo 0` directive with no matching `%endmacro`.

## Control Flow
The preprocessor enters macro-definition mode and reaches EOF while `defining` remains active; cleanup should emit the expected error.

## Dependencies
Depends on `pp_cleanup` and macro-definition state in `nasm-pp.c`.

## Integration Points
Run by `nasmpp_test.sh` with expected diagnostics in `macroeof-err.errwarn`.

## Risks
EOF cleanup paths differ between dependency-only and normal passes; changes may suppress, duplicate, or reword the diagnostic.

## Test/Build Signals
Passing means an expected nonzero-error test result without a crash or hang.
