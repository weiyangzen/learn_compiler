# Research: sources/valgrind/none/tests/scripts/filter_linenos

## Purpose
Filters script-test stderr/stdout by removing volatile line-number text. It makes expected output stable across shells and platforms.

## Important APIs/Data Structures
A `/bin/sh` script computes its directory and pipes `filter_stderr` output through `sed 's/ line [0-9]*://'`.

## Control Flow
The script runs `filter_stderr`, then applies one sed substitution to the stream and writes the result to stdout.

## Dependencies
Depends on POSIX shell/script execution semantics and sibling test harness files declared in `Makefile.am`. No project source outside the listed script itself was needed for this report.

## Integration Points
Used by `.vgtest` script-execution regressions to check Valgrind's handling of shebang parsing, exec errors, fallback execution, and output normalization.

## Risks
Behavior can vary across kernels, shells, and libc diagnostics; expected files must account for platform differences. File mode and current working directory are important for execution tests.

## Test/Build Signals
Passing signals are stable normalized stdout/stderr in the surrounding script tests. These files generally have no standalone build step.
