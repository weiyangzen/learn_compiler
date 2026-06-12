# Research: sources/rust-clippy/clippy_lints/src/iter_not_returning_iterator.rs

## Purpose
`iter_not_returning_iterator.rs` implements `ITER_NOT_RETURNING_ITERATOR`. It reports methods named `iter` or `iter_mut` whose return type does not implement `Iterator`.

## Important APIs/data structures
The stateless `IterNotReturningIterator` pass checks trait items and inherent impl items. `check_sig` normalizes the function output type and tests it against the diagnostic `Iterator` trait.

## Control flow
`check_trait_item` handles trait methods named `iter` or `iter_mut`. `check_impl_item` handles inherent methods with those names but skips methods inside trait impls. `check_sig` requires an implicit self receiver, obtains the erased-region output type, normalizes it in the current typing environment, and emits if it does not implement `Iterator`.

## Dependencies
The lint depends on HIR trait/impl item signatures, parent HIR inspection, rustc function signature queries, normalization, and `implements_trait`.

## Integration points
`lib.rs` registers it as a late pass. It is related to `iter_without_into_iter` but focuses on the direct convention that `iter` methods should return iterators.

## Risks
Trait implementation checks can be conservative for opaque, projected, or generic return types. It only lints methods with implicit self, so associated functions named `iter` are ignored.

## Test/build signals
Tests should cover trait methods, inherent methods, trait impl methods, iterator and non-iterator return types, generic/opaque returns, `iter_mut`, and no-self functions. Build risks include normalization and HIR parent APIs.
