# Research: sources/valgrind/tests/check_makefile_consistency

## Purpose
This shell checker verifies that regression-test files and filters are consistently listed in each test directory's `Makefile.am` distribution variables.

## Important APIs/Data Structures
The main API is shell function `parse_makefile`, which flattens continuation lines, expands simple `$(VAR)` references, evaluates `$(addsuffix ...)`, and removes `$(noinst_SCRIPTS)` references. The script tracks an aggregate `rc`.

## Control Flow
For each supplied directory, it finds nested `Makefile.am` files, parses them, checks local `.exp*`, `.gdb`, and `.vgtest` files against `EXTRA_DIST`, checks filter scripts against `dist_noinst_SCRIPTS`, checks generated `filter*.in` outputs against `noinst_SCRIPTS`, and verifies declared files exist.

## Dependencies
Depends on POSIX shell tools `find`, `awk`, `sed`, `grep`, `ls`, `dirname`, and the local Automake naming conventions.

## Integration Points
Called from `post_regtest_checks`; it protects the test suite's release packaging and keeps filter scripts available in distributed tarballs.

## Risks
The parser handles only a subset of Automake syntax, so complex Makefile expressions may be misinterpreted. Filenames with whitespace are not supported. The comment says `nor` where it means `not`, but behavior is clear.

## Test/Build Signals
Exit status is the build signal: zero means consistency checks passed; nonzero lines identify missing or stale declarations by `Makefile.am:1`.
