# Research: sources/rust/compiler/rustc_trait_selection/src/solve/delegate.rs

## Purpose
This file adapts `rustc_infer::InferCtxt` to the `rustc_next_trait_solver::delegate::SolverDelegate` trait. It is the main compatibility layer through which the generic next solver allocates variables, evaluates constants, records region constraints, handles special compiler queries, and applies rustc-specific fast paths.

## Important APIs and Data Structures
- `SolverDelegate<'tcx>(InferCtxt<'tcx>)` is a transparent wrapper with `Deref<Target = InferCtxt>`.
- `From<&InferCtxt> for &SolverDelegate` lets callers view an inference context as the solver delegate without allocation.
- `known_no_opaque_types_in_storage` guards fast paths that are invalid when opaque type storage may guide inference.
- The `rustc_next_trait_solver::delegate::SolverDelegate` impl supplies canonical construction, fast-path goal handling, fresh variable creation, leak checking, const evaluation, well-formed goal generation, region constraint extraction, associated item eligibility, and transmutability checks.

## Control Flow
`build_with_canonical` creates a next-solver-enabled inference context and instantiates canonical input. `compute_goal_fast_path` handles common cases before full solving: ambiguous trait goals with unresolved self type, trivial `Sized`/`MetaSized`, pure `Copy`/`Clone`, dyn compatibility, region/type outlives registration, ty-var subtyping unification, const arg infer ambiguity, and trivially well-formed terms. Region constraints are copied and deduplicated without draining inference state. Associated item lookup uses the specialization graph and typing mode to decide whether a default item is projectable. Transmutability erases/anonymizes regions, converts the `Assume` const, and delegates to `rustc_transmute`.

## Dependencies
This module depends on `rustc_infer` canonical query APIs and inference operations, `rustc_middle::ty` typing modes and predicate structures, `rustc_next_trait_solver` delegate contracts, specialization graph helpers, constant evaluation helpers, and `rustc_transmute`.

## Integration Points
All next-solver evaluations in fulfillment, normalization, proof-tree inspection, and selection pass through this delegate. It also feeds query responses by creating canonical contexts and exposes rustc-specific behavior that the generic solver cannot know, such as lang item fast paths and specialization eligibility.

## Risks
Fast paths must be conservative because they can skip full candidate assembly and therefore skip inference guidance or region-dependent behavior. Opaque type storage and erased typing modes are explicitly guarded. Region constraint deduplication cannot drain state because solver probes may inspect responses. Associated item eligibility depends on typing mode and specialization finality, so mistakes can reveal defaults too early or hide valid projections. Transmutability currently collapses `Answer::If` to no solution.

## Test and Build Signals
Next-solver trait selection, projection, outlives, const-evaluation, specialization, and transmutability tests cover this adapter. Regression signals include changed ambiguity, premature success, hidden defaults in polymorphic contexts, and ICEs from invalid region or opaque interactions.
