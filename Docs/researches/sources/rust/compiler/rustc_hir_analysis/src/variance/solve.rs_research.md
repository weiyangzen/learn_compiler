# Research: sources/rust/compiler/rustc_hir_analysis/src/variance/solve.rs

## Purpose

This file solves variance constraints after terms and constraints have been built. It repeatedly refines inferred variance variables to a fixed point, then writes solved slices into a crate variance map keyed by definition id.

## Important APIs and Data Structures

- `solve_constraints(constraints_cx) -> ty::CrateVariancesMap<'tcx>` is the entry point from the variance coordinator.
- `SolveContext` owns the `TermsContext`, gathered `Constraint` list, and `solutions: Vec<ty::Variance>`.
- `glb(v1, v2)` implements the greatest lower bound for the variance lattice: bivariant at the top, invariant at the bottom, with covariant and contravariant incomparable.
- `SolveContext::solve` performs fixed-point propagation.
- `SolveContext::create_map` allocates final variance slices and returns a `DefIdMap<&'tcx [ty::Variance]>`.
- `enforce_const_invariance` recursively forces const generic parameters to invariant.
- `evaluate` recursively evaluates constant, transform, and inferred variance terms.

## Control Flow

`solve_constraints` initializes every inferred solution to `Bivariant`, then overwrites hardcoded lang item entries from `terms_cx.lang_items`. `SolveContext::solve` loops over constraints until no solution changes. Each constraint evaluates its variance term, combines that with the current solution using `glb`, and stores a stricter result when necessary.

After solving, `create_map` walks each item start index, slices the contiguous solution range for that item, allocates it in the tcx arena, enforces const invariance through the generic parent chain, and normalizes bivariant function generics to invariant because functions may have unused generic parameters.

## Dependencies

The file depends on `ConstraintContext` and `Constraint` from `constraints`, `TermsContext`, `VarianceTerm`, and `InferredIndex` from `terms`, `DefIdMap`, `ty::Variance`, and `Variance::xform` for transform-term evaluation.

## Integration Points

The solver is called only after `terms.rs` has assigned contiguous inferred indices and `constraints.rs` has produced constraints against those indices. Its output is the `CrateVariancesMap` consumed by `variances_of` in `mod.rs` and by downstream type checking and trait logic that consult item variances.

## Risks

The solver relies on lattice monotonicity and contiguous inferred ranges per item. Breaking either property can produce wrong variance slices. `enforce_const_invariance` mutates the allocated slice and must cover parent generics as well as own generics. Function bivariant-to-invariant fallback is a semantic special case; removing it would expose unused function generics as bivariant.

## Test/Build Signals

Build signals are successful compilation of `rustc_hir_analysis`. Behavioral signals include variance inference tests reaching stable fixed points, lang item variance for `PhantomData` and `UnsafeCell`, const generic variance always invariant, and no debug traces showing endless updates.
