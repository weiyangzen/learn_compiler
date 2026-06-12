# Research: sources/valgrind/none/tests/scripts/say-hello.helper

## Purpose
Provides the helper interpreter target for the relative shebang tests.

## Important APIs/Data Structures
A simple `/bin/sh` script that runs `echo hello`.

## Control Flow
It is invoked indirectly as a shebang interpreter by `relative1` and `relative2`.

## Dependencies
Depends on POSIX shell/script execution semantics and sibling test harness files declared in `Makefile.am`. No project source outside the listed script itself was needed for this report.

## Integration Points
Used by `.vgtest` script-execution regressions to check Valgrind's handling of shebang parsing, exec errors, fallback execution, and output normalization.

## Risks
Behavior can vary across kernels, shells, and libc diagnostics; expected files must account for platform differences. File mode and current working directory are important for execution tests.

## Test/Build Signals
Passing signals are stable normalized stdout/stderr in the surrounding script tests. These files generally have no standalone build step.
