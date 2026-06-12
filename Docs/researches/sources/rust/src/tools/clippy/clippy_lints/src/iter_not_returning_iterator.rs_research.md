# Research: sources/rust/src/tools/clippy/clippy_lints/src/iter_not_returning_iterator.rs

## Purpose
This file implements `ITER_NOT_RETURNING_ITERATOR`, a pedantic lint for methods named `iter` or `iter_mut` whose return type does not implement `Iterator`. It enforces the Rust API convention that these names produce iterator values.

## Important APIs/Data Structures
The pass is `IterNotReturningIterator`. It inspects `TraitItemKind::Fn` and inherent `ImplItemKind::Fn` signatures. The shared helper `check_sig` normalizes the return type and checks it against the diagnostic `Iterator` trait via `implements_trait`.

## Control Flow
`check_trait_item` checks all trait methods named `iter` or `iter_mut`. `check_impl_item` checks inherent impl methods with those names but skips methods inside trait impls, because trait contracts can define different semantics. `check_sig` requires an implicit self receiver, erases late-bound regions, normalizes the return type in the current typing environment, and emits a lint if the return type does not implement `Iterator`.

## Dependencies
The file depends on HIR item/impl/trait item forms, `LateContext` type queries, `Unnormalized::new_wip` normalization, Clippy trait-implementation utilities, and diagnostic symbols for `iter`, `iter_mut`, and `Iterator`.

## Integration Points
`lib.rs` declares `mod iter_not_returning_iterator;` and registers `IterNotReturningIterator` as a late pass. It complements `iter_without_into_iter.rs`, but this lint only validates the return type of existing method names.

## Risks
False positives may occur for APIs that intentionally use `iter` terminology differently, which is why this is pedantic. Normalization failures fall back to the unnormalized type, so unusual associated type or opaque return cases may be conservative.

## Test/Build Signals
Tests should include inherent `iter`/`iter_mut`, trait method signatures, trait impl methods that should be skipped, return types that implement `Iterator`, and return types that do not. Build signals are availability of the `Iterator` diagnostic item and type normalization.
