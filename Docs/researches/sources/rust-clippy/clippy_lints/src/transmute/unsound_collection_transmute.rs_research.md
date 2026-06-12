# Research: sources/rust-clippy/clippy_lints/src/transmute/unsound_collection_transmute.rs

## Purpose
Implements `UNSOUND_COLLECTION_TRANSMUTE`, detecting transmutes between the same standard collection type when generic component layouts differ.

## Important APIs/Data Structures
`check` compares source and destination `Ty` values and delegates layout comparison to `utils::is_layout_incompatible`.

## Control Flow
The check requires both sides to be the same ADT, limits diagnostics to known collection diagnostic names, then zips generic type arguments and lints if any argument pair has incompatible size or ABI alignment.

## Dependencies
Uses rustc ADT/type inspection, diagnostic names for `Vec`, maps, sets, heaps, and deques, plus `span_lint`.

## Integration Points
Part of the transmute lint dispatcher, usually after broad validity checks have already identified a transmute call.

## Risks
Only same-collection transmutes are considered, so cross-collection unsoundness is outside scope. Unknown layout information suppresses linting to avoid speculative diagnostics.

## Test/Build Signals
Test with `Vec<T>` and map/set transmutes where `T` changes size/alignment, plus equal-layout cases. Build signal is successful use of collection diagnostic symbols.
