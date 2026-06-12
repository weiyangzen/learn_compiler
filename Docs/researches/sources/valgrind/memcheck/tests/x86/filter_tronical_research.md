# Research: sources/valgrind/memcheck/tests/x86/filter_tronical

## Purpose
This stderr filter normalizes output for the `tronical` assembly regression test.

## Important APIs and Data Structures
It is a POSIX shell pipeline. It invokes `./filter_stderr "$@"`, then uses two `sed` expressions to replace function-location parenthesized details for `get` and `main` with `(...)`.

## Control Flow
The script runs the generic local stderr filter first, pipes the result through a `sed` normalization for `get`, then through another for `main`.

## Dependencies
It depends on `filter_stderr`, `sed`, and stable text patterns containing `: get (...)` and `: main (...)`.

## Integration Points
The `tronical.vgtest` test uses this to keep expected diagnostics stable across symbol/address formatting differences.

## Risks
Regex drift in Valgrind diagnostics can leave unstable details unfiltered or over-filter unrelated text.

## Test/Build Signals
Passing test output should match `tronical` expectations after function-specific location details are collapsed.
