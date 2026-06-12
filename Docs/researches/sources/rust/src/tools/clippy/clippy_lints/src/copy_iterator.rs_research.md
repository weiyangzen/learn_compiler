# Research: sources/rust/src/tools/clippy/clippy_lints/src/copy_iterator.rs

## Purpose
This file implements `COPY_ITERATOR`, warning when a `Copy` type implements `Iterator`, which can lead to confusing implicit copies of iterator state.

## Important APIs/data structures
`CopyIterator` is a late lint pass. `check_item` looks for impl items with a trait reference and uses `is_copy` plus diagnostic item lookup for `Iterator`.

## Control flow
For each item, the lint matches trait impls, obtains the self type of the impl, checks whether it is `Copy`, resolves the implemented trait, and emits a warning if the trait is the standard `Iterator` diagnostic item. The diagnostic notes that `IntoIterator` may be a better design.

## Dependencies
It depends on rustc HIR item and impl structures, type-of queries, Clippy copy-type utility, diagnostic item symbols, and diagnostics.

## Integration points
It is a standalone late item lint and has no configuration or MSRV dependency.

## Risks
There are legitimate `Copy` iterators, so the lint is pedantic. The lint deliberately reports design risk rather than unsoundness.

## Test/build signals
Tests should cover derived `Copy` iterator types, non-Copy iterator types, `IntoIterator` impls, generic `Copy` bounds, and non-standard traits named `Iterator`.
