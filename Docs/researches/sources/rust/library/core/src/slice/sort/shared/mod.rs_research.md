# Research: sources/rust/library/core/src/slice/sort/shared/mod.rs

## Purpose
Provides shared support for slice sorting: module wiring for pivot and small-sort helpers, a specialization marker for `Freeze`, and detection of an already sorted or reverse-sorted run at the start of a slice.

## Important APIs/data structures
`pub(crate) trait FreezeMarker` is an unsafe specialization marker implemented for `T: Freeze`. `find_existing_run<T, F>(v, is_less) -> (usize, bool)` returns the length of the initial monotonic run and whether it is strictly descending.

## Control flow
`find_existing_run` returns `(len, false)` for slices shorter than 2. Otherwise it compares the first two elements to choose ascending versus strictly descending scanning. It advances while adjacent elements maintain the selected relation and returns the run length plus the descending flag.

## Dependencies
Imports `crate::marker::Freeze`. Declares `pivot` and `smallsort` submodules. Uses unchecked indexing inside a length-guarded unsafe block.

## Integration points
Stable driftsort and unstable ipnsort use run detection for adaptive behavior and reverse descending runs before sorting. Small-sort and stable quicksort use `FreezeMarker` to choose implementations that can safely observe copied values.

## Risks
The specialization marker is explicitly safety-relevant. Incorrect use of `FreezeMarker` can make comparator-observed interior mutations unsound. `find_existing_run` assumes comparator calls are meaningful and can classify only the prefix run.

## Test/build signals
No local tests. Build signals include `cfg_attr(... allow(dead_code))` for size-optimized and 16-bit builds where some shared helpers may be unused.
