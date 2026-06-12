# Research: sources/rust/src/tools/clippy/clippy_lints/src/iter_without_into_iter.rs

## Purpose
This file implements two pedantic API-shape lints: `INTO_ITER_WITHOUT_ITER` and `ITER_WITHOUT_INTO_ITER`. Together they encourage exported types to provide both reference `IntoIterator` implementations and conventional inherent `iter`/`iter_mut` methods.

## Important APIs/Data Structures
The pass is `IterWithoutIntoIter`. Helpers include `is_nameable_in_impl_trait`, which rejects opaque return types for suggestions, and `is_ty_exported`, which restricts linting to externally visible ADTs. The logic uses deref chains, inherent method lookup, normalized trait projections, and diagnostic items for `IntoIterator` and `Iterator`.

## Control Flow
`check_item` detects `impl IntoIterator for &T` or `&mut T`, derives the expected method name from mutability, ensures neither `T` nor its deref targets already have `iter`/`iter_mut`, finds the associated `IntoIter` span, and suggests an inherent method forwarding through UFCS. `check_impl_item` detects exported inherent `iter`/`iter_mut` methods with simple self signatures, nameable return types, empty own generics, and iterator return types, then checks whether the corresponding reference type lacks `IntoIterator`. If so, it suggests an impl using `Item` and `IntoIter` projections.

## Dependencies
The file depends on HIR impl structures, type normalization/projection helpers, `implements_trait`, deref-chain analysis, exported visibility, snippet extraction, and diagnostic symbols.

## Integration Points
`lib.rs` registers `IterWithoutIntoIter` as a late pass. The lint complements `iter_not_returning_iterator.rs` by checking the API contract around valid iterator-returning methods rather than just method names.

## Risks
Suggestions are explicitly best effort because lifetimes, generics, imports, and opaque return types can require manual adjustment. The lint deliberately avoids internal types and slice deref cases to prevent noisy or impossible suggestions.

## Test/Build Signals
Tests should cover exported versus private types, mutable and immutable reference implementations, deref targets with existing methods, slices, opaque return types, generic methods, and suggestion text. Build signals are successful normalized projection creation for `Iterator::Item` and `IntoIterator::IntoIter`.
