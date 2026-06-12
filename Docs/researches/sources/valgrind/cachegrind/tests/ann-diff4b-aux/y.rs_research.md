# Research: sources/valgrind/cachegrind/tests/ann-diff4b-aux/y.rs

## Purpose
This is the changed `y.rs` fixture on the `ann-diff4b` side of Cachegrind annotation diff tests.

## Important APIs/Data Structures
There are no APIs. Its fixture data is six uppercase lines, `ONE` through `SIX`.

## Control Flow
The file is not executable. It is source text consumed by `cg_annotate` diff logic.

## Dependencies
It is included in `EXTRA_DIST` for the `ann-diff4` test set.

## Integration Points
Compared with `ann-diff4a-aux/y.rs`, this file adds the `SIX` line, so it exercises how annotation diff output handles source growth.

## Risks
The added line is intentional test data; removing it or changing casing would reduce or alter the diff scenario.

## Test/Build Signals
Successful `ann-diff4` output comparison indicates the fixture is still interpreted correctly.
