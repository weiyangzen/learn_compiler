# Research: sources/valgrind/none/tests/scripts/relative1

## Purpose
Tests use of a relative interpreter path directly after `#!`.

## Important APIs/Data Structures
The only line is `#!./say-hello.helper`, pointing to a sibling helper script.

## Control Flow
When executed from the expected directory, the kernel/Valgrind interpreter path resolution should invoke `say-hello.helper`.

## Dependencies
Depends on POSIX shell/script execution semantics and sibling test harness files declared in `Makefile.am`. No project source outside the listed script itself was needed for this report.

## Integration Points
Used by `.vgtest` script-execution regressions to check Valgrind's handling of shebang parsing, exec errors, fallback execution, and output normalization.

## Risks
Behavior can vary across kernels, shells, and libc diagnostics; expected files must account for platform differences. File mode and current working directory are important for execution tests.

## Test/Build Signals
Passing signals are stable normalized stdout/stderr in the surrounding script tests. These files generally have no standalone build step.
