# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/lines_filter_map_ok.rs

## Purpose
Warns that applying `flatten`, `filter_map(Result::ok)`, or `flat_map(Result::ok)` to `std::io::Lines` can run forever if the iterator repeatedly yields `Err`.

## Important APIs/Data Structures
The entry points are `check_flatten` and `check_filter_or_flat_map`. Shared helper `emit` creates the diagnostic and suggestion to use `map_while(Result::ok)`.

## Control Flow
Both checks require an `Iterator` method, a receiver adjusted type of `IoLines`, and an MSRV that supports `Iterator::map_while`. The filter/flat-map path recognizes either `Result::ok` as a path or a closure `|x| x.ok()` where the method resolves to the result-ok diagnostic item. Matching cases call `emit`.

## Dependencies
Uses Clippy diagnostics, MSRV gates, method resolution helpers, HIR closure/body matching, and diagnostic item symbols.

## Integration Points
Called by method lint dispatch for `flatten`, `filter_map`, and `flat_map` chains. Emits `LINES_FILTER_MAP_OK`.

## Risks
The suggestion is `MaybeIncorrect` because changing from unbounded error skipping to stopping at the first error changes runtime behavior, but it avoids a pathological infinite stream of errors.

## Test/Build Signals
Tests should cover `lines().flatten()`, `filter_map(Result::ok)`, `filter_map(|x| x.ok())`, `flat_map`, non-`IoLines` iterators, and MSRV below `map_while`.
