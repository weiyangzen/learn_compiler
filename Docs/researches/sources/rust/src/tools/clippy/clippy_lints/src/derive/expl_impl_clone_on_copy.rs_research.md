# Research: sources/rust/src/tools/clippy/clippy_lints/src/derive/expl_impl_clone_on_copy.rs

## Purpose
This helper implements `EXPL_IMPL_CLONE_ON_COPY`, warning when a `Copy` type has an explicit manual `Clone` implementation that should usually be derived or omitted.

## Important APIs/Data Structures
The main API is `pub(super) fn check`. It evaluates the current trait impl, the self ADT, generic arguments, `Copy` and `Clone` trait availability, representation, and field safety.

## Control Flow
The helper returns unless the current impl is `Clone` for a non-union ADT. It checks whether the concrete type is `Copy`, or whether a generic ADT has any local `Copy` impl. It then rejects cases where generic parameters lack `Clone`, packed generic structs cannot derive safely, fields are unsafe, or the lint is allowed/fulfilled. Otherwise it emits a help diagnostic.

## Dependencies
It relies on rustc lang items, local trait impl lookup, type iteration over generic arguments, Clippy type helpers `is_copy` and `implements_trait`, ADT representation metadata, and `fulfill_or_allowed`.

## Integration Points
`derive/mod.rs` calls this helper only for non-automatically-derived impls, making it the manual-impl counterpart to derive consistency checks.

## Risks
Deriving `Clone` on generic or packed types may introduce bounds or codegen constraints, so the helper includes multiple conservative exits. Unsafe fields and unions are excluded because derive behavior differs.

## Test/Build Signals
Tests should include plain `Copy` structs, generic `Copy` impls, non-`Copy` types, unions, packed structs with parameters, unsafe fields, generic parameters without `Clone`, and allow attributes.
