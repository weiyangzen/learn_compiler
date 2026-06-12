# Research: sources/valgrind/none/tests/sigprocmask.c

## Purpose
Tests `sigprocmask` handling when `set` is NULL and `how` should be ignored by the real API contract. The file intentionally passes an invalid `how` value.

## Important APIs/Data Structures
Uses `sigset_t oldset` and constant `TRASH = 123`. No helper functions are defined.

## Control Flow
`main()` calls `sigprocmask(TRASH, NULL, &oldset)`. It exits failure if the call returns 0 and exits success otherwise, based on the source comment's expected behavior for this regression.

## Dependencies
Depends on `_GNU_SOURCE`, `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, and `<errno.h>`.

## Integration Points
Generic syscall-wrapper test for signal mask API argument validation as seen by Valgrind/libc.

## Risks
The source comment says `how` should be ignored when `set` is NULL, but the code expects nonzero/error; this tension is part of the regression's historical behavior and should be checked against expected files before changing.

## Test/Build Signals
Passing signal is exit status as expected by the harness. There is no normal output.
