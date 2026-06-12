# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/unsound_collection_transmute.rs

## Purpose
Flags transmutes between the same standard collection type when generic component layouts differ, making the collection representation unsound to reinterpret.

## Important APIs/Data Structures
The API is `check(cx, e, from_ty, to_ty) -> bool`. It compares `ty::Adt` definitions and generic arguments, using `is_layout_incompatible` from `transmute::utils`.

## Control Flow
The check requires both types to be the same ADT and for the ADT diagnostic name to be a known collection such as `Vec`, `HashMap`, `BTreeSet`, or `VecDeque`. It zips generic type arguments and lints if any pair has different size or ABI alignment.

## Dependencies
Uses rustc type kinds, diagnostic item names, Clippy symbols, and the shared layout helper.

## Integration Points
Called by the transmute lint dispatcher. The `true` return tells the dispatcher that this specific collection lint emitted a diagnostic.

## Risks
It only checks layout size/alignment, not all semantic invariants of collection internals. If layout computation fails, the shared helper suppresses the lint.

## Test/Build Signals
Tests should cover same collection with incompatible element/key/value types, compatible layout aliases, different ADTs that must not lint, and each named collection family.
