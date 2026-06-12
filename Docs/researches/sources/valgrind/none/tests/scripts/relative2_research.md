# Research: sources/valgrind/none/tests/scripts/relative2

## Purpose
Tests a relative interpreter path with leading/trailing whitespace and path components.

## Important APIs/Data Structures
The shebang uses `../scripts/./say-hello.helper` with surrounding spaces.

## Control Flow
Execution validates trimming and relative-path handling for shebang interpreter names.

## Dependencies
Depends on POSIX shell/script execution semantics and sibling test harness files declared in `Makefile.am`. No project source outside the listed script itself was needed for this report.

## Integration Points
Used by `.vgtest` script-execution regressions to check Valgrind's handling of shebang parsing, exec errors, fallback execution, and output normalization.

## Risks
Behavior can vary across kernels, shells, and libc diagnostics; expected files must account for platform differences. File mode and current working directory are important for execution tests.

## Test/Build Signals
Passing signals are stable normalized stdout/stderr in the surrounding script tests. These files generally have no standalone build step.
