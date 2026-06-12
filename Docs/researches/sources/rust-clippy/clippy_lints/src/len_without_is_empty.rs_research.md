# Research: sources/rust-clippy/clippy_lints/src/len_without_is_empty.rs

## Purpose
`len_without_is_empty.rs` implements `LEN_WITHOUT_IS_EMPTY`. It reports exported traits or inherent impls that expose a public `len` method without a matching public `is_empty` method with an appropriate signature.

## Important APIs/data structures
The stateless `LenWithoutIsEmpty` pass uses `LenOutput` to model acceptable `len` outputs: integral, `Option<integral>`, or `Result<integral>`. Helpers inspect async function opaque output, generic arguments, trait/supertrait methods, and inherent impl methods.

## Control flow
`check_item` handles exported traits, calling `check_trait_items` when a trait has a `len(self)` method. That helper recursively collects supertraits and accepts inherited `is_empty`. `check_impl_item` handles exported inherent `len` methods with a self receiver and return type, resolves the implemented local type, computes `LenOutput`, and calls `check_for_is_empty`. That function resolves through type aliases to the ADT, searches inherent impls for `is_empty`, and reports absent, private, or signature-mismatched methods with notes.

## Dependencies
The lint depends on HIR trait/impl/type nodes, effective visibility, function signature queries, supertrait traversal, type alias and async opaque type inspection, diagnostic item lookup for `Option` and `Result`, and `fulfill_or_allowed`.

## Integration points
`lib.rs` registers `LenWithoutIsEmpty` as a late pass. It supports `len_zero` by encouraging APIs that make `.is_empty()` available and by recognizing async and fallible length APIs.

## Risks
Signature matching is strict and may reject unconventional but sensible `is_empty` forms. Async return extraction depends on opaque type bounds shape. Type aliases that do not resolve to ADTs are skipped.

## Test/build signals
Tests should cover traits, supertraits, exported and private APIs, absent/private/wrong-signature `is_empty`, aliases, async `len`, `Option` and `Result` outputs, receiver mutability, and allow/expect behavior. Build risks include opaque type and trait item APIs.
