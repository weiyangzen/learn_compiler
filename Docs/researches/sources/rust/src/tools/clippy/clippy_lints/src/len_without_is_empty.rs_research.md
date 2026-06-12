# Research: sources/rust/src/tools/clippy/clippy_lints/src/len_without_is_empty.rs

## Purpose
This file implements `LEN_WITHOUT_IS_EMPTY`, a style lint for exported traits and inherent impls that provide `len` without a compatible `is_empty`. It enforces an API convention that avoids costly or unclear length checks.

## Important APIs/Data Structures
The pass is `LenWithoutIsEmpty`. The helper enum `LenOutput` classifies `len` return values as integral, `Option<integral>`, or `Result<integral>`, including async function outputs. Signature helpers compute expected `is_empty` signatures and validate output compatibility. Trait checking uses a `DefIdSet` of the trait and supertraits.

## Control Flow
`check_item` handles exported traits by looking for a `len(self)` method and then searching current and supertraits for an `is_empty(self)` method. `check_impl_item` handles exported inherent `len` methods with one implicit self argument and a supported return type. It resolves the self type, finds inherent `is_empty`, and reports missing, private, or incompatible signatures. `fulfill_or_allowed` checks both the method and type declaration HIR ids before emitting.

## Dependencies
The lint depends on HIR trait/impl metadata, effective visibility, associated item queries, type signatures, async opaque output inspection, supertrait enumeration, diagnostic names for `Option`/`Result`, and Clippy diagnostics.

## Integration Points
`lib.rs` registers `LenWithoutIsEmpty` as a late pass. It pairs with `len_zero.rs`: `len_zero` only suggests `.is_empty()` when such a method exists and is stable.

## Risks
Async signature support is pattern-based on opaque `Future` output constraints. Type aliases require unwrapping to the underlying ADT for inherent impl lookup. Private `is_empty` and unexpected signatures produce diagnostics that are useful but can surprise APIs with intentionally different semantics.

## Test/Build Signals
Tests should cover exported/private types, traits with supertrait `is_empty`, missing/private/bad-signature methods, `len` returning integral/Option/Result and async equivalents, type aliases, and lint-level allowance across method/type ids. Build signals include correct associated item and signature queries.
