# Research: sources/rust/compiler/rustc_macros/src/type_visitable.rs

## Purpose

This derive helper emits `TypeVisitable<TyCtxt<'tcx>>` implementations for compiler types that need type-tree visitor traversal.

## Important APIs/data structures

`type_visitable_derive` is the only exported helper. It filters fields with `#[type_visitable(ignore)]`, ensures `'tcx` exists, adds generic bounds, and emits `visit_with`.

## Control flow

The derive rejects unions. It filters ignored bindings before generating traversal. Each visited binding calls `TypeVisitable::visit_with`, branches through `VisitorResult::branch`, returns residuals on break, and returns `VisitorResult::output()` after all fields continue.

## Dependencies

The implementation uses `synstructure`, `syn`, and `quote`. Generated code depends on `rustc_middle::ty::{TypeVisitable, TypeVisitor, VisitorResult, TyCtxt}` and `core::ops::ControlFlow`.

## Integration points

Derived visitors plug into rustc type traversal routines, allowing type visitors to short-circuit while walking complex data structures.

## Risks

Ignored fields are invisible to visitors and can hide embedded type data if misapplied. The implementation binds by move for matching but takes `&self`, relying on synstructure-generated patterns over references. Union derives panic.

## Test/build signals

Downstream crates deriving `TypeVisitable` are the main compile check. Behavioral signals come from type visitor tests that expect short-circuiting and full traversal of non-ignored fields.
