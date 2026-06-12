# Research: sources/rust-clippy/clippy_lints/src/methods/new_ret_no_self.rs

## Purpose
This file implements `NEW_RET_NO_SELF`, a style lint for methods named `new` that do not return `Self` or a type containing `Self`. It handles both inherent impl methods and trait method declarations.

## Important APIs/Data Structures
The file exposes `check_impl_item(cx, impl_item, self_ty, implements_trait)` and `check_trait_item(cx, trait_item)`. It uses `return_ty` to obtain the declared return type, `contains_ty_adt_constructor_opaque` to allow opaque or constructor-containing return types around `Self`, and `ty::TraitRef::identity(...).self_ty()` to construct the trait `Self` type. Diagnostics are emitted with `span_lint`.

## Control Flow
For impl items, the checker skips trait impls because the lint belongs on the trait definition. It then requires the method name to be `new`, obtains the return type, compares it with the impl self type, and accepts return types that contain the self type through ADT constructors or opaque types. Otherwise it lints the impl item span. For trait items, it requires the name `new`, obtains the return type and trait `Self`, and lints when the return type does not contain `Self`.

## Dependencies
Dependencies are `clippy_utils::diagnostics::span_lint`, `clippy_utils::return_ty`, `clippy_utils::ty::contains_ty_adt_constructor_opaque`, rustc HIR `ImplItem` and `TraitItem`, rustc type APIs, `sym::new`, and `super::NEW_RET_NO_SELF`.

## Integration Points
`Methods::check_impl_item` calls `check_impl_item` after `should_implement_trait` and `wrong_self_convention` processing. `Methods::check_trait_item` calls `check_trait_item` after trait-item self-convention checks. This lint is item-based rather than expression-based, so it is not dispatched through `check_methods`.

## Risks
The lint is convention-based and can be noisy for builder factories or APIs where `new` intentionally returns another type. Trait impl skipping is important to avoid duplicate or misplaced diagnostics. Type containment checks must understand opaque and wrapper returns well enough to avoid false positives for `impl Trait` or `Result<Self, E>`-style APIs.

## Test/Build Signals
Tests should cover inherent `fn new() -> Self`, `fn new() -> Result<Self, E>`, `fn new() -> Other`, trait declarations returning and not returning `Self`, and trait impl methods that should not lint independently. Build risks come from changes in rustc return type extraction, trait self-type construction, or opaque type containment helpers.
