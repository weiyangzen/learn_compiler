# Research: sources/rust/compiler/rustc_lint/src/static_mut_refs.rs

## Purpose

This file implements the `static_mut_refs` late lint. It warns, and in Rust 2024 denies, creating shared or mutable references to mutable statics, because such references can easily violate aliasing rules and cause undefined behavior.

## Important APIs and Data Structures

`StaticMutRefs` implements `check_expr` and `check_stmt`. `StaticMutInfo` carries the diagnostic span and `DefId` for a mutable static. `path_is_static_mut` strips field accesses and recognizes paths resolving to non-nested `static mut` definitions.

`emit_static_mut_refs` chooses labels, notes, raw-pointer suggestions, and interior-mutability help. `interior_mutability_suggestion`, `static_mutability_span`, `find_word`, `is_ident_char`, and `extend_trailing_space` support a suggestion to remove `mut` from a `static mut` declaration when the type already has interior mutability.

## Control Flow

`check_expr` handles explicit `&STATIC` or `&mut STATIC` expressions, computing a suggestion span that skips leading whitespace and parentheses, then suggests `&raw const` or `&raw mut` when the expression is not from expansion. It also handles method calls on a static mut when the resolved method receiver is a reference.

`check_stmt` handles `let ref x = STATIC_MUT` and `let ref mut x = STATIC_MUT` binding patterns. All detected paths call `emit_static_mut_refs`, which emits `RefOfMutStatic` with notes appropriate to shared or mutable references and optional interior-mutability guidance.

## Dependencies

The pass depends on HIR expression and pattern forms, type-dependent method resolution, function signatures for receiver mutability, static def-kind metadata, type freeze checks, local HIR lookup, source-map snippets, and span arithmetic through `BytePos`.

## Integration Points

The lint is future-incompatible for the Rust 2024 `static-mut-references` edition error and has an edition override to `Deny` in Edition 2024. Its suggestions connect to raw reference syntax and interior mutability migration strategies.

## Risks

The suggestion for removing `mut` is source-text based and noted as a FIXME; unusual formatting or attributes could prevent or misplace it, though the code uses guarded span/snippet checks. Method-call detection depends on resolved receiver type. Macro expansions suppress raw-pointer suggestions to avoid invalid edits.

## Test and Build Signals

Tests should cover shared and mutable borrows, `ref` and `ref mut` bindings, field access through a static mut, method receivers, macro-generated references, Rust 2024 deny behavior, and interior-mutability static declarations. Build signals include HIR def-kind changes for statics and method signature query changes.
