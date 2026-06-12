# Research: sources/rust/compiler/rustc_infer/src/infer/outlives/obligations.rs

## Purpose

This file lowers type and region outlives obligations into primitive region constraints and post-inference verifications. Its main job is to reduce obligations like `T: 'a` into region outlives edges or `VerifyBound` checks that lexical/NLL region solvers can process.

## Important APIs/data structures

- `InferCtxt::register_outlives_constraint`, `register_region_eq_constraint`, `register_region_outlives_constraint`, and `register_type_outlives_constraint` enqueue or directly emit constraints from predicates.
- `process_registered_region_obligations` drains delayed `TypeOutlivesConstraint`s, normalizes them, and lowers them with `TypeOutlives`.
- `TypeOutlives<'cx, 'tcx, D>` performs structural lowering through a delegate.
- `TypeOutlivesDelegate` abstracts the target for emitted subregion constraints and verify constraints.
- `VerifyBoundCx` from `verify.rs` supplies bounds for params, placeholders, and aliases.

## Control flow

Region outlives predicates are converted from `'a: 'b` into the solver's `sub_regions(origin, 'b, 'a)` convention. Type outlives predicates are delayed because full type inference and implied bounds may not be known yet. Processing loops until normalization no longer adds new region obligations, with a recursion-limit guard.

For each normalized `T: 'a`, `TypeOutlives::type_must_outlive` computes outlives components and lowers each component. Concrete region components emit subregion constraints. Param and placeholder components emit verify constraints based on environment-derived bounds. Alias components use a heuristic: empty args are ignored; unresolved non-region inference triggers delayed bugs; no declared bounds with infer regions or opaque aliases decomposes args; a unique definition/env bound emits a direct subregion edge; otherwise a verify condition is emitted.

## Dependencies

The file depends on `OutlivesEnvironment`, `VerifyBoundCx`, `push_outlives_components`, `OpportunisticRegionResolver`, `SubregionOrigin`, `TypeOutlivesConstraint`, `GenericKind`, `VerifyBound`, trait obligation causes, `NoSolution`, and the next solver's `rustc_type_ir::region_constraint` utilities.

## Integration points

This is called from `resolve_regions_with_normalize` before lexical resolution. It also supports next-solver constraint destructuring for regionck and borrowck via `destructure_solver_region_constraints_for_regionck` and `destructure_solver_region_constraints_for_borrowck`. The `InferCtxt` delegate pushes constraints into the region constraint collector used by the lexical resolver.

## Risks

Alias outlives lowering is intentionally heuristic and can add too few edges, causing inference failures even when a solution exists. Normalization may generate more obligations, so recursion behavior matters. The next-solver destructuring currently flattens `Or` like `And` per FIXME, which is an important semantic caveat. Global types are skipped as uninteresting, so `is_global` must stay aligned with lifetime relevance.

## Test/build signals

Signals include tests for `T: 'a`, projection/associated type outlives, opaque alias outlives, higher-ranked assumptions, solver region constraints, and diagnostics that distinguish direct region constraints from verify failures.
