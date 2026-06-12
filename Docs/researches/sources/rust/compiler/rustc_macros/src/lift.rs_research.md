# Research: sources/rust/compiler/rustc_macros/src/lift.rs

## Purpose

`lift.rs` implements the `Lift` derive, generating implementations of `rustc_middle::ty::Lift<TyCtxt<'__lifted>>` for compiler data structures that can be moved into a different type-context lifetime.

## Important APIs and Data Structures

- `lift_derive` is the derive handler.
- It uses `synstructure::Structure` to add generic bounds, move-bind fields, and construct variant bodies.
- It creates a new lifetime generic `__lifted`.
- It computes the generated associated `Lifted` type by replacing `'tcx` with `'__lifted` and type generic arguments with their `Lifted` associated types.

## Control Flow

The derive adds bounds for generics and move bindings for all fields. It builds the target `Lifted` type from the input ident and adjusted generic arguments. For each variant, it reconstructs the same variant while applying `__tcx.lift(field)` to each field. Finally it adds the `__lifted` impl generic and emits a `Lift<TyCtxt<'__lifted>>` implementation with `type Lifted` and `lift_to_interner`.

## Dependencies

It depends on `quote`, `syn::parse_quote`, and `synstructure`. The generated code depends on `rustc_middle::ty::{Lift, TyCtxt}`.

## Integration Points

`rustc_macros::lib` exports this as `#[derive(Lift)]` with optional `#[lift]` helper attributes. Rustc middle/type-system data structures use it to avoid hand-writing lifetime-lifting boilerplate.

## Risks

The generic transformation is specialized: only the `'tcx` lifetime is replaced, and type generic arguments are assumed to have a `Lifted` associated type. More complex generic arguments are left unchanged. Generated code assumes every field can be lifted through `TyCtxt::lift`.

## Test and Build Signals

Signals include deriving `Lift` for structs and enums with `'tcx`, other lifetimes, and type parameters, compile errors for unliftable fields, and type-system tests that move values between inference/type contexts successfully.
