# Research: sources/valgrind/cachegrind/tests/ann-diff4a-aux/w.rs

## Purpose
This is a three-line source fixture for the first side of the Cachegrind `ann-diff4` annotation-diff test.

## Important APIs/Data Structures
There are no code APIs. The data is the ordered line sequence `one`, `two`, `three`.

## Control Flow
The file is not executed. Annotation tooling reads it as source text while comparing `ann-diff4a.cgout` and `ann-diff4b.cgout`.

## Dependencies
It is listed in `EXTRA_DIST` by the Cachegrind tests makefile under `ann-diff4a-aux`.

## Integration Points
Its matching counterpart in `ann-diff4b-aux/w.rs` has the same content, helping the diff test cover unchanged files alongside modified files.

## Risks
Small edits are visible to expected annotation output. Because this is fixture text, formatting and line endings are part of the test surface.

## Test/Build Signals
No build occurs. The relevant signal is a stable `ann-diff4` result during Cachegrind tests.
