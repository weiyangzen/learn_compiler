# Research: sources/rust-clippy/clippy_lints/src/iter_without_into_iter.rs

## Purpose
`iter_without_into_iter.rs` implements `INTO_ITER_WITHOUT_ITER` and `ITER_WITHOUT_INTO_ITER`. It enforces idiomatic pairing between reference `IntoIterator` impls and inherent `iter` or `iter_mut` methods for exported types.

## Important APIs/data structures
The stateless `IterWithoutIntoIter` pass uses helpers `is_nameable_in_impl_trait` and `is_ty_exported`. It relies on `deref_chain`, inherent method lookup, trait implementation checks, and `make_normalized_projection` for `Iterator::Item`.

## Control flow
`check_item` detects `impl IntoIterator for &T` or `&mut T`, determines the expected `iter` method name, verifies no inherent method exists on the type or its deref chain, finds the `IntoIter` associated type span, requires the underlying type to be exported, and suggests an inherent forwarding method. `check_impl_item` detects exported inherent `iter` or `iter_mut` methods with the expected self receiver and iterator return type, verifies no matching `IntoIterator` impl for `&T` or `&mut T`, and suggests a trait impl.

## Dependencies
The lint depends on HIR impl/item APIs, trait diagnostic items for `IntoIterator` and `Iterator`, type export visibility, inherent method lookup, normalized associated type projections, and source snippets.

## Integration points
`lib.rs` registers it as a late pass. It works with API-surface lints by restricting diagnostics to exported types to avoid suggesting unused internal methods.

## Risks
Suggestions are explicitly best effort because lifetimes, imports, and associated type spelling may need manual adjustment. Opaque return types are skipped for trait impl suggestions because associated `impl Trait` is not nameable there.

## Test/build signals
Tests should cover immutable and mutable reference impls, deref-chain methods, slices, exported vs private types, opaque returns, generic/lifetime-heavy methods, existing trait impls, and suggestion quality. Build risks include trait projection and HIR impl APIs.
