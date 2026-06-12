# Research: sources/yasm/modules/preprocs/nasm/tests/Makefile.inc

## Purpose
Registers NASM preprocessor regression tests and their expected artifacts with the automake-style test distribution.

## Important APIs/Data Structures
Uses `TESTS +=` for `nasmpp_test.sh` and `EXTRA_DIST +=` for assembly sources, `.hex` expected binaries, and `.errwarn` expected diagnostics.

## Control Flow
The included make fragment contributes test files to the parent build. The shell harness discovers and runs the listed assembly fixtures through Yasm.

## Dependencies
Depends on the parent makefile including this fragment and on `out_test.sh` being available through `${srcdir}`.

## Integration Points
Included by the NASM preprocessor module build configuration. It connects source fixtures to continuous or local `make check` execution.

## Risks
Adding or renaming a test without updating `EXTRA_DIST` can omit it from release tarballs. Expected diagnostic files must stay synchronized with preprocessor behavior.

## Test/Build Signals
Presence in `TESTS` makes `nasmpp_test.sh` part of the automated test suite; distribution checks verify all referenced files exist.
