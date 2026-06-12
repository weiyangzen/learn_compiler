# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/borrowed_box.rs

## Purpose
This helper implements the `BORROWED_BOX` type lint for `&Box<T>` in type positions, recommending `&T` when the box indirection is unnecessary.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, lt, mut_ty) -> bool`. Supporting helpers are `is_any_trait` for the `Box<dyn Any>` exemption and `get_bounds_if_impl_trait` for detecting synthetic `impl Trait` bounds that need parenthesized suggestions.

## Control Flow
The function only proceeds for borrowed immutable `Box<T>` path types with non-parenthesized generic arguments. It skips `Box<Any>` and `&mut Box<T>`, preserves explicit lifetimes, parenthesizes ambiguous trait-object or `impl Trait` suggestions, then emits a replacement suggestion.

## Dependencies
It depends on HIR type paths, lang item lookup for `Box`, diagnostic item lookup for `Any`, snippets, and rustc generic-bound HIR data.

## Integration Points
`types/mod.rs` calls this helper when recursively visiting `TyKind::Ref`. A true return stops recursion into the boxed inner type for that branch.

## Risks
The suggestion is not machine-applicable because trait items, coercions, and downstream signatures may break if changed mechanically. The lint must preserve syntax around trait-object bounds to avoid invalid suggested code.

## Test/Build Signals
Tests should cover explicit and elided lifetimes, trait objects with multiple bounds, `impl Trait`, `Box<dyn Any>`, mutable borrowed boxes, and nested type recursion. Build risk comes from HIR generic parameter and trait-object representation changes.
