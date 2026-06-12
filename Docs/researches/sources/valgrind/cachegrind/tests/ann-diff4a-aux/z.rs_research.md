# Research: sources/valgrind/cachegrind/tests/ann-diff4a-aux/z.rs

## Purpose
This three-line fixture appears only on the `ann-diff4a` side of the Cachegrind annotation-diff auxiliary tree.

## Important APIs/Data Structures
There are no code APIs. The source data is the lowercase sequence `one`, `two`, `three`.

## Control Flow
The file has no runtime flow; test scripts and `cg_annotate` read it as source context.

## Dependencies
It is distributed by the Cachegrind tests makefile with `ann-diff4a.cgout`.

## Integration Points
Its absence from the `ann-diff4b-aux` list allows the diff test to cover files present on one side of a comparison.

## Risks
Removing or renaming this file would weaken the fixture coverage for asymmetric source trees. Any content edit can change expected output.

## Test/Build Signals
No compilation occurs. A passing `ann-diff4` test indicates the annotator handles this side-only source file as expected.
