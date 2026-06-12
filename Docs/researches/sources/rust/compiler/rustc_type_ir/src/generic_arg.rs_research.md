# Research: sources/rust/compiler/rustc_type_ir/src/generic_arg.rs

## Purpose

`generic_arg.rs` defines the small sum types that classify interner-specific generic arguments and projection terms. It provides the common discriminants used by interner-agnostic code without fixing the storage representation.

## Important APIs/Data Structures

- `GenericArgKind<I>` has `Lifetime(I::Region)`, `Type(I::Ty)`, and `Const(I::Const)` variants.
- `TermKind<I>` has `Ty(I::Ty)` and `Const(I::Const)` variants for values that can appear as associated type/const terms.
- Both derive `GenericTypeVisitable` and, on nightly, serialization and stable hashing helpers.

## Control Flow

There is no active algorithm in this file. Control flow is supplied by consumers matching on `GenericArgKind` or `TermKind`, for example flag computation, folding, fast rejection, predicate construction, and inherent trait helpers.

## Dependencies

The file depends only on `Interner`, `derive_where`, optional `rustc_macros`, and `rustc_type_ir_macros::GenericTypeVisitable`.

## Integration Points

`GenericArgKind` is returned by the `GenericArg<I>` trait in `inherent.rs` and is the common route for converting between interner-owned generic arguments and their semantic category. `TermKind` is returned by `Term<I>` and is used by alias relations, projection predicates, well-formedness predicates, and normalization predicates.

## Risks

The enum shape is foundational. Adding a new generic argument category would require coordinated changes throughout folding, visiting, fast rejection, flag computation, relation, printing, and solver code. The current APIs assume a term is exactly type-or-const, not lifetime.

## Test/Build Signals

Exhaustive matches across the crate provide the primary build signal. Useful behavioral tests are generic argument construction, associated const/type projection goals, and any interner implementation that converts into or out of these kinds.
