# Research: sources/rust/src/tools/clippy/clippy_lints/src/self_named_constructors.rs

## Purpose
Implements `SELF_NAMED_CONSTRUCTORS`, warning when an inherent associated function constructor has the same name as its type.

## Important APIs/Data Structures
The pass inspects `ImplItemKind::Fn`, parent impl items, `return_ty`, and `contains_adt_constructor` to verify constructor-like return types.

## Control Flow
`check_impl_item` skips methods with `self` and non-functions, obtains the parent impl and self type, excludes trait impls, confirms the return type contains/equals the self ADT, then compares the lowercase type name with the function name, ignoring underscores in the function name.

## Dependencies
Uses rustc HIR impl item and parent item APIs, type queries, Clippy return type helper, and ADT-constructor type utilities.

## Integration Points
Late lint over impl items. It focuses on inherent constructors, not trait functions or methods.

## Risks
Name normalization is simple lowercase plus underscore removal, so unusual casing/acronyms may be noisy. Constructor detection for generic/self-containing return types must avoid non-constructors.

## Test/Build Signals
Tests should cover `Foo::foo`, `Foo::f_o_o`, `new` not linted, methods with `self`, trait impls excluded, generics, aliases, return types containing self, and macro spans.
