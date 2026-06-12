# Research: sources/rust-clippy/clippy_lints/src/types/borrowed_box.rs

## Purpose
Implements the `BORROWED_BOX` type lint for `&Box<T>` signatures and type positions.

## Important APIs/Data Structures
`check` examines a reference type's inner `MutTy`; helpers `is_any_trait` and `get_bounds_if_impl_trait` protect special trait-object and `impl Trait` cases.

## Control Flow
The check recognizes immutable references to the `Box` lang item, extracts its type parameter, skips `Box<Any>` and mutable references, builds a replacement `&T` suggestion with lifetime and parentheses as needed, and emits the lint.

## Dependencies
Uses HIR type paths/generic arguments, lang item lookup, diagnostic item lookup for `Any`, snippets, and `span_lint_and_sugg`.

## Integration Points
Called from `types/mod.rs` while recursively traversing `TyKind::Ref` nodes.

## Risks
Applicability is unspecified because changing public or trait-facing types can break implementations and coercion behavior.

## Test/Build Signals
UI tests should cover immutable/mutable `&Box<T>`, explicit lifetimes, trait objects with bounds, `impl Trait`, `Box<Any>`, and nested type traversal.
