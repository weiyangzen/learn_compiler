# Research: sources/valgrind/tests/post_regtest_checks

## Purpose
This post-regression shell script runs consistency checks after Valgrind regression testing finishes.

## Important APIs/Data Structures
Key variables are `abs_top_srcdir`, `test_dir`, and `errors`. It invokes `check_makefile_consistency` and `check_headers_and_includes`.

## Control Flow
It treats the first argument as the absolute source root, shifts it away, runs makefile consistency checks on the remaining directories, then runs header/include policy checks on the source root, returning nonzero if either fails.

## Dependencies
Depends on POSIX shell and the two sibling checker scripts under `tests/`.

## Integration Points
Integrated at the end of the regression suite to catch packaging and source-boundary mistakes that ordinary tests may not exercise.

## Risks
If called with a non-absolute or wrong source root, delegated checks will inspect the wrong tree or fail. It aggregates failures but does not preserve individual exit codes.

## Test/Build Signals
Printed check banners and final exit status are the main signals.
