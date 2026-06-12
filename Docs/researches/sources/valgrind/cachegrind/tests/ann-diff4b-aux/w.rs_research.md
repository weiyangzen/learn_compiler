# Research: sources/valgrind/cachegrind/tests/ann-diff4b-aux/w.rs

## Purpose
This is the `ann-diff4b` counterpart to the `w.rs` file in the `ann-diff4a` auxiliary tree, used as unchanged source content in a directory-level annotation diff.

## Important APIs/Data Structures
There are no APIs or executable structures. The important data is three lowercase lines: `one`, `two`, `three`.

## Control Flow
The file is static input to Cachegrind annotation tools. It is never compiled or run.

## Dependencies
It is included in `EXTRA_DIST` next to `ann-diff4b.cgout`.

## Integration Points
Together with the matching `ann-diff4a-aux/w.rs`, this file checks that unchanged source files remain stable in diff output.

## Risks
Any edit to line text or line endings creates a false source difference and can break expected output.

## Test/Build Signals
Passing `ann-diff4` expected-output comparison is the signal that this fixture remains aligned.
