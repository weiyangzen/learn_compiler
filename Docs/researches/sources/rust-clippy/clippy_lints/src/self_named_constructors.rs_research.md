# Research: sources/rust-clippy/clippy_lints/src/self_named_constructors.rs

## Purpose
This file implements `SELF_NAMED_CONSTRUCTORS`, which warns when an inherent associated function that constructs `Self` has the same name as its type.

## Important APIs/Data Structures
The pass checks `ImplItemKind::Fn` items without an implicit self parameter. It uses `return_ty` and `contains_adt_constructor` to determine whether the function is constructor-like.

## Control Flow
`check_impl_item` rejects methods with `self`, non-functions, trait impls, and functions whose return type is not `Self` or does not contain the self ADT constructor. It resolves the implemented type's item name, lowercases it, and compares it to the function name both directly and with underscores removed. Matching names trigger a lint.

## Dependencies
It depends on Clippy return-type and ADT-constructor helpers, rustc HIR impl item/item APIs, type-of lookup, and local node resolution.

## Integration Points
The lint runs on impl items and intentionally only applies to inherent impl constructors, not trait methods.

## Risks
Name comparison lowercases the type name and strips underscores from method names, which catches common style variants but may flag intentional APIs. It does not provide an automatic rename because naming is project-specific.

## Test/Build Signals
Tests should cover inherent constructors, regular methods, trait impls, generic self types, constructors returning wrappers containing `Self`, underscore/case variants, and non-constructor associated functions. Build risks include impl item and type APIs.
