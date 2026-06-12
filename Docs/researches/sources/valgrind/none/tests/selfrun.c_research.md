# Research: sources/valgrind/none/tests/selfrun.c

## Purpose
Checks Valgrind client-request visibility by printing the `RUNNING_ON_VALGRIND` macro value from inside a running process.

## Important APIs/Data Structures
Includes `valgrind.h` and uses `RUNNING_ON_VALGRIND` in `printf`. There are no custom data structures.

## Control Flow
`main()` prints `RUNNING_ON_VALGRIND=<n>` and returns 0.

## Dependencies
Depends on `<stdio.h>` and Valgrind's public `valgrind.h` header.

## Integration Points
Integrates as a simple none-tool test showing whether the binary detects execution under Valgrind.

## Risks
The expected value depends on whether the test is run under Valgrind or natively. Including the correct public header path is required at build time.

## Test/Build Signals
Passing output is the expected numeric macro value for the harness mode. Build failure indicates missing Valgrind headers.
