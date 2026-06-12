# Research: sources/valgrind/memcheck/tests/amd64-linux/filter_defcfaexpr

## Purpose
Normalizes `defcfaexpr` backtraces so the important function name survives while paths and line numbers become stable `bogus.S:0` output.

## Important APIs/Data Structures
Shell pipeline built from `grep`, `sed`, `awk`, or parent filter scripts. Its data structure is the stream of stderr/stdout lines from a `.vgtest` run.

## Control Flow
Reads stdin or arguments from the test harness, applies textual normalization in pipeline order, and writes normalized output for comparison.

## Dependencies
Depends on `/bin/sh` and standard POSIX text tools plus parent scripts such as `../filter_stderr` or `../filter_allocs`.

## Integration Points
Referenced by `.vgtest` files in the same directory to make expected output stable across PIDs, paths, line numbers, libc type spellings, or OS naming differences.

## Risks
Overbroad substitutions can hide real regressions; underbroad substitutions cause noisy expected-output diffs. Field-based parsing is sensitive to Valgrind trace format changes.

## Test/Build Signals
Test/build signal is executable script packaging via `dist_noinst_SCRIPTS` and stable harness diffs against `.stderr.exp` or `.stdout.exp` files.
