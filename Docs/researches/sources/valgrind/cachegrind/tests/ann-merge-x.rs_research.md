# Research: sources/valgrind/cachegrind/tests/ann-merge-x.rs

## Purpose
This five-line source fixture is used by Cachegrind annotation merge tests to supply one source side for merged profile output.

## Important APIs/Data Structures
There are no executable APIs. The data structure is the ordered source line list `one` through `five`.

## Control Flow
No runtime control flow exists. The merge test controls how `.cgout` data is mapped to this source file.

## Dependencies
It is listed in `EXTRA_DIST` with `ann-merge1a.cgout`, `ann-merge1b.cgout`, and expected outputs.

## Integration Points
It pairs with `ann-merge-y.rs` to test merged annotation across separate source files.

## Risks
Line count and text changes affect expected merged annotation results. The `.rs` suffix should not be interpreted as requiring Rust compilation.

## Test/Build Signals
Passing `ann-merge` Cachegrind tests are the validation signal.
