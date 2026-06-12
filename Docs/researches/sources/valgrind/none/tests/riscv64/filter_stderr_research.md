# Research: sources/valgrind/none/tests/riscv64/filter_stderr

## Purpose
This stderr filter normalizes RV64 test output before comparison, delegating common filtering to the shared none-test filter.

## Important APIs/data structures
The file is a short shell script. It computes `dir=\`dirname $0\`` and then executes `$dir/../filter_stderr`.

## Control flow
When invoked by the test harness, the script resolves its own directory and hands stdin/stdout processing to the parent directory's `filter_stderr` script.

## Dependencies
It depends on `/bin/sh`, `dirname`, executable permissions, and the existence of `sources/valgrind/none/tests/filter_stderr`.

## Integration points
The script is listed in `Makefile.am` as `dist_noinst_SCRIPTS` and is used by RV64 `.vgtest` files to share stderr normalization with the broader none-test suite.

## Risks
Relative path assumptions can fail if invoked from an unexpected location or if directory layout changes. Because it delegates completely, parent filter changes affect RV64 tests.

## Test/build signals
Successful use produces normalized stderr identical to the parent filter. Failures appear as missing-script execution errors or unfiltered stderr mismatches.
