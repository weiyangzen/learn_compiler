# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/new_ret_no_self.rs

## Purpose
This helper implements `NEW_RET_NO_SELF`, warning when methods named `new` do not return `Self` or a type containing `Self`. It applies to inherent impl methods and trait method definitions.

## Important APIs/Data Structures
- `check_impl_item(cx, impl_item, self_ty, implements_trait)` handles inherent impl items.
- `check_trait_item(cx, trait_item)` handles trait definitions.
- `return_ty` obtains the declared return type from an item owner.
- `contains_ty_adt_constructor_opaque` allows return types that contain the self type behind constructors or opaque types.
- Trait self type is built with `ty::TraitRef::identity(...).self_ty()`.

## Control Flow
For impl items, the helper skips trait implementations because the lint should be emitted at the trait definition instead. It then requires the method name to be `new`, compares the return type with the impl self type, and accepts return types that contain the self type through supported wrappers. If neither condition holds, it lints the impl item span.

For trait items, it requires the name `new`, derives the trait `Self` type, and lints if the return type does not contain that self type.

## Dependencies
The module depends on `clippy_utils::return_ty`, type containment utilities, HIR impl/trait item structures, `LateContext`, rustc type APIs, and `rustc_span::sym::new`.

## Integration Points
`mod.rs` calls this helper from `check_impl_item` and `check_trait_item` after external-macro filtering and after the pass has derived self type and trait-implementation status. It is not dispatched from `check_methods`.

## Risks
The lint enforces a naming convention rather than a hard correctness rule, so intentional constructors returning builders or handles may be reported. The impl-side skip for trait implementations prevents duplicate or misplaced diagnostics. Return-type containment must correctly recognize aliases, opaque types, and wrappers to avoid false positives.

## Test/Build Signals
Tests should cover inherent `fn new() -> Self`, wrapper returns like `Result<Self, E>`, returns not containing `Self`, trait declarations, trait impls that should not duplicate the trait diagnostic, and opaque/constructor-containing return types. Build signals include compatibility of `return_ty` and rustc type-containment helpers.

