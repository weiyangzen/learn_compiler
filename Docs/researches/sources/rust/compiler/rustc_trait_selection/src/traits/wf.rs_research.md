# Research: sources/rust/compiler/rustc_trait_selection/src/traits/wf.rs

## Purpose
This file defines what well-formedness means for Rust type-system terms and clauses. It creates the trait, region, const, and `WellFormed` obligations needed by type checking, item checking, implied bounds, and the trait solver.

## Important APIs/Data Structures
Primary entry points are `obligations`, `unnormalized_obligations`, `trait_obligations`, `clause_obligations`, and `object_region_bounds`. `WfPredicates` is the visitor that accumulates `PredicateObligations`. `Elaborate` controls whether supertrait obligations are elaborated for impl checking.

## Control Flow
The public functions initialize `WfPredicates`, visit the term or clause, and usually normalize the produced predicates unless the next solver is active. The visitor handles each `TyKind` and `ConstKind`: nominal types add predicates from their definition, references add referent outlives obligations, arrays add element `Sized` and length type obligations, dyn types add object lifetime and dyn-compatibility checks, aliases add projection or inherent projection requirements, and unresolved inference variables are converted into deferred WF obligations.

## Dependencies
The file uses `InferCtxt`, `TyCtxt`, HIR item spans, `traits::normalize`, `traits::util::elaborate`, language items such as `Sized`, `ConstParamTy`, and `BikeshedGuaranteedNoDrop`, plus feature gates for generic pattern and generic const behavior.

## Integration Points
WF obligations feed fulfillment and selection through `PredicateObligations`. `trait_obligations` is used by impl and trait checking; `clause_obligations` validates where clauses; `object_region_bounds` is consumed by dyn object lifetime reasoning.

## Risks
The code deliberately avoids progress-free cycles on unresolved inference variables. Missing a WF obligation can permit invalid hidden types, unsized fields, or broken implied bounds; adding too many obligations can reject valid programs. Diagnostics also depend on span rewriting for associated item obligations.

## Test/Build Signals
Relevant tests include UI coverage for well-formedness, object lifetime defaults, impl supertrait obligations, generic const expressions, pattern types, closures in TAITs, and associated type bounds. Query builds should show no escaping-bound-var assertions or normalization obligations beyond expected outlives predicates.
