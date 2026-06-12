# Research: sources/rust/compiler/rustc_macros/src/type_foldable.rs

## Purpose

This derive helper emits `TypeFoldable<TyCtxt<'tcx>>` implementations for compiler types that participate in type folding.

## Important APIs/data structures

`type_foldable_derive` configures `'tcx`, adds generic bounds, and generates `try_fold_with` and `fold_with`. `has_ignore_attr` detects `#[type_foldable(identity)]` on fields.

## Control flow

The derive rejects unions, ensures a `'tcx` impl generic exists, binds variants by move, and reconstructs each variant. For normal fields it calls `TypeFoldable::try_fold_with(field, __folder)?` or `TypeFoldable::fold_with(field, __folder)`. Identity fields are copied through unchanged.

## Dependencies

The macro uses `synstructure`, `syn`, and `quote`. Generated code depends on `rustc_middle::ty::{TypeFoldable, TypeFolder, FallibleTypeFolder, TyCtxt}`.

## Integration points

Derived implementations are used by rustc type and HIR-adjacent data structures to transform embedded types, regions, and constants through folders.

## Risks

`#[type_foldable(identity)]` bypasses traversal and must only be used for fields whose contents are intentionally invariant. Moving bindings means the generated implementation consumes `self`; field types must support the generated reconstruction. Unions are unsupported.

## Test/build signals

`cargo check -p rustc_macros` catches derive syntax. Downstream type folding tests and compiler crates deriving `TypeFoldable` validate trait compatibility and traversal behavior.
