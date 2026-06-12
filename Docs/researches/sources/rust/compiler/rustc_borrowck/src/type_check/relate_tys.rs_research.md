# Research: sources/rust/compiler/rustc_borrowck/src/type_check/relate_tys.rs

## Purpose

This file provides MIR borrow-check-specific type relating. It relates expected and found types under variance, converts region relationships into NLL outlives constraints at the appropriate MIR locations, handles higher-ranked binders, placeholders, existential region variables, opaque types, and deferred trait/alias obligations.

## Important APIs and Data Structures

- `TypeChecker::relate_types` relates two `Ty` values under covariant, invariant, contravariant, or bivariant semantics.
- `TypeChecker::eq_args` invariantly relates generic argument lists.
- `NllTypeRelating` is the relation engine. It stores the `TypeChecker`, `Locations`, `ConstraintCategory`, universe diagnostic info, ambient variance, and accumulated variance diagnostic info.
- `relate_opaques` handles local opaque aliases with old-solver subtyping support by inserting inference variables before calling opaque handling.
- `enter_forall`, `instantiate_binder_with_existentials`, `next_placeholder_region`, and `next_existential_region_var` implement binder instantiation for higher-ranked relations.
- `push_outlives` converts a region relation into an `OutlivesConstraint`.

## Control Flow

Public callers create an `NllTypeRelating` and invoke `relate`. As the `TypeRelation` walks the type structure, it transforms the ambient variance through type parameter variance. Type variables on the left may be instantiated; non-region inference variables on the right are rejected. Opaque aliases either structurally combine, defer alias-related predicates, or use local opaque handling depending on solver mode and alias kind.

When regions are encountered, covariance emits `a: b` and contravariance emits `b: a`; invariant contexts emit both. Binder comparison instantiates one side with placeholders and the other with existential region variables according to variance, with invariant comparison doing both directions. Predicate-emitting hooks register well-formedness, alias-relate, and opaque obligations through `InstantiateOpaqueType`, which scrapes region constraints back into the borrow-check constraint store.

## Dependencies

The file depends on rustc inference relation traits, `TypeRelation`, `PredicateEmittingRelation`, type-combining helpers, trait obligation types, solver `Goal`, and MIR `ConstraintCategory`. It writes `OutlivesConstraint` values into `TypeChecker.constraints` and uses `UniverseInfo` plus `RegionCtxt` for diagnostics and debug origins. It is tightly coupled to `type_check/mod.rs` through `TypeChecker`, `Locations`, and `InstantiateOpaqueType`.

## Integration Points

`TypeChecker` calls this module from assignment checks, call input/output checks, projection checks, user type annotations, closure parent argument equality, aggregate field checks, reborrow constraints, and many helper paths. Constraint conversion later consumes the outlives constraints produced here. The module also coordinates with the inference context's opaque-type machinery and trait selection so obligations generated during type relation are incorporated into borrow checking.

## Risks

Variance handling is central: swapping `sup` and `sub` incorrectly would invert lifetime constraints. Higher-ranked binder handling depends on creating placeholders before existentials in the right order so universes are correct. The old-solver opaque path is intentionally described as temporary and messy; it eagerly generalizes to support subtyping and may differ from the new solver. The relation assumes the right-hand type has no unresolved non-region inference variables, and violations become bugs. Placeholder mapping must remain consistent with `MirTypeckRegionConstraints.placeholder_region`.

## Test and Build Signals

Coverage should come from borrow-check and type-check UI tests involving subtyping, higher-ranked function types, opaque types, alias relate goals, generic argument equality, closure and coroutine bounds, and variance-sensitive lifetime errors. Build failures would surface through `rustc_borrowck`. There are no direct tests in this file, so regression detection depends on the compiler suite and diagnostics for NLL region constraints.
