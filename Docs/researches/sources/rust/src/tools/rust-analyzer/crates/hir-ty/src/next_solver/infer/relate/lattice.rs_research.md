# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/relate/lattice.rs

## Purpose

This file implements common lattice operations over next-solver types: greatest lower bound and least upper bound. It combines two related values, creates fresh variables when inference variables are involved, emits subtype/equality obligations, and delegates structural combination to `rustc_type_ir` combine helpers.

## Important APIs and Data Structures

- `LatticeOpKind::{Glb, Lub}` identifies the direction of the operation and can be inverted under contravariance.
- `LatticeOp<'infcx, 'db>` stores the inference context, trace, parameter environment, current lattice kind, and accumulated `PredicateObligations`.
- `LatticeOp::new` constructs an operation; `into_obligations` extracts emitted obligations.
- The `TypeRelation` impl handles type args, variance, types, regions, consts, and binders.
- `PredicateEmittingRelation` impl lets the operation register predicates, goals, and alias-relate predicates.

## Control Flow

For invariant positions, `relate_with_variance` emits an equality obligation and returns the left value. Covariant positions use the current lattice kind, contravariant positions temporarily invert GLB/LUB, and bivariant positions return the left value. Type combination shallow-resolves both sides. If either side is an inference type variable, the operation creates a fresh type variable `v` and relates it to both inputs with subtype obligations in the direction implied by GLB or LUB. Otherwise it delegates to `super_combine_tys`.

Region combination calls region constraint storage: GLB of reference types uses a region LUB, while LUB of reference types uses a region GLB. Binder combination is exact if equal; otherwise escaping bound vars force invariant relation, and non-escaping binders are combined under a dummy binder.

## Dependencies

The file depends on `rustc_type_ir` relation/combine traits, variance metadata, alias relation directions, and visitability checks. It integrates with local `InferCtxt`, `TypeTrace`, `ParamEnv`, `Predicate`, `Goal`, `Obligation`, `Region`, `Ty`, `Const`, and the region constraint collector.

## Integration Points

`LatticeOp` is used by inference operations that need a common supertype or subtype, such as coercion and type merging. It emits obligations through the same path as equality/subtyping relations. Region lattice results are stored as constraints in `region_constraints`, and alias equality is deferred as an `AliasRelate` predicate.

## Risks

The bivariant case is explicitly a FIXME and may be overly permissive. Ordering in `relate_bound` is intentional to reduce unnecessary obligations; changing it can affect coercion behavior. Higher-ranked GLB/LUB is conservative and falls back to invariance, which can increase ambiguity. Region GLB/LUB naming is easy to confuse because type GLB maps to region LUB and type LUB maps to region GLB.

## Test and Build Signals

Signals include coercion tests that infer common types, subtype merging with inference variables, variance-sensitive generic arguments, region GLB/LUB constraints on references, ambiguous higher-ranked binder combinations, and alias relation obligations being emitted instead of forcing structural normalization.
