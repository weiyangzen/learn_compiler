# Research: sources/rust/compiler/rustc_public/src/visitor.rs

## Purpose

`visitor.rs` defines a traversal framework for stable type-system structures, allowing clients to walk types, constants, regions, generic args, binders, predicates, and function signatures with early exit.

## Important APIs and Data Structures

- `Visitor` has hook methods `visit_ty`, `visit_const`, and `visit_reg`, each returning `ControlFlow`.
- `Visitable` provides `visit` and `super_visit`.
- Implementations cover `Ty`, `TyConst`, `MirConst`, `Opaque`, `Allocation`, `UnevaluatedConst`, `ConstDef`, `Option<T>`, `Promoted`, `GenericArgs`, `Region`, `GenericArgKind`, `RigidTy`, `Vec<T>`, `Binder<T>`, `ExistentialPredicate`, `TermKind`, and `FnSig`.

## Control Flow

Top-level `visit` methods call visitor hooks for types, constants, and regions; default hooks call `super_visit`. Each `super_visit` structurally descends into child values and uses `?` on `ControlFlow` to stop traversal when a visitor breaks.

## Dependencies

The module depends on `std::ops::ControlFlow`, stable type definitions from `ty.rs`, `Opaque`, and `TyConst`.

## Integration Points

Visitors can be used by analyses that need to inspect stable type graphs without duplicating structural traversal logic. The traversal follows the shapes produced by the stable conversion modules.

## Risks

Traversal is intentionally shallow for opaque data, allocation bytes/provenance, definitions, promoted IDs, and regions. `Pattern` payloads are not recursively visited except through `RigidTy::Pat` visiting the base type. Analyses that need every semantic dependency must account for skipped opaque or identifier-only fields.

## Test and Build Signals

Tests should verify traversal order and early break behavior for nested arrays, references, tuples, dynamic predicates, generic args, MIR constants, and binders, plus confirm that opaque/allocation/definition leaves do not recurse.
