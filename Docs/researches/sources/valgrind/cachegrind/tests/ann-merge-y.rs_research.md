# Research: sources/valgrind/cachegrind/tests/ann-merge-y.rs

## Purpose
This six-line source fixture complements `ann-merge-x.rs` in Cachegrind annotation merge tests.

## Important APIs/Data Structures
There are no code APIs. The meaningful content is six lowercase word lines from `one` to `six`.

## Control Flow
The file is static source input, not executable code.

## Dependencies
It is distributed by `Makefile.am` with the annotation merge `.cgout`, `.vgtest`, and expected-output files.

## Integration Points
It lets merge tests verify source lookup and cost aggregation when merged output spans multiple source files with different lengths.

## Risks
Changing text, count, or path can desynchronize expected annotation output.

## Test/Build Signals
The merge fixture is validated by the `ann-merge1` and related Cachegrind test comparisons.
