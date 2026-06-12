# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/trait_goals.rs

## Purpose
This file implements evaluation of trait goals for the next trait solver. A trait goal is a predicate such as `T: Trait<Args>` with positive or negative polarity. The file provides the `assembly::GoalKind` implementation for `TraitPredicate<I>`, builtin trait candidate construction, structural auto/sized/copy-style decomposition, `Unsize` special cases, and final merging/preference logic for evaluated trait candidates.

## Important APIs/Data Structures
- `impl<D, I> assembly::GoalKind<D> for TraitPredicate<I>` is the main candidate assembly surface for trait predicates. It exposes the self type, trait ref, trait id, assumption matching, impl matching, trait aliases, auto traits, and many builtin trait candidates.
- `EvalCtxt<'_, D>` methods in this file provide trait-specific helper operations: `consider_builtin_dyn_upcast_candidates`, `consider_builtin_unsize_to_dyn_candidate`, `consider_builtin_upcast_to_principal`, `consider_builtin_array_unsize`, `consider_builtin_struct_unsize`, `disqualify_auto_trait_candidate_due_to_possible_impl`, `probe_and_evaluate_goal_for_constituent_tys`, `merge_trait_candidates`, `compute_trait_goal`, and `try_stall_coroutine`.
- `TraitGoalProvenVia` records whether a solved trait goal was proven by miscellaneous/global machinery, a parameter environment candidate, or an alias bound. Normalization uses this to avoid selecting a different class of proof than the trait goal used.
- Candidate and response types come from the solver core: `Candidate<I>`, `CandidateSource`, `BuiltinImplSource`, `Certainty`, `CanonicalResponse`, `NoSolution`, `NoSolutionOrRerunNonErased`, `RerunNonErased`, and `FailedCandidateInfo`.
- `SizedTraitKind`, `CandidatePreferenceMode`, `AliasBoundKind`, `ParamEnvSource`, `RerunReason`, `MaybeInfo`, and `OpaqueTypesJank` drive special cases for marker traits, sizedness hierarchy, opaque reruns, and ambiguity.

## Control Flow
Trait solving starts in `compute_trait_goal`, which assembles and evaluates all candidates using `assemble_and_evaluate_candidates(goal, AssembleCandidatesFrom::All)`, computes the trait's candidate preference mode, and delegates to `merge_trait_candidates`.

Candidate construction first uses cheap rejection where possible. `consider_impl_candidate` compares impl trait refs with `DeepRejectCtxt`, rejects polarity mismatches, treats reservation impls as coherence-only ambiguity, instantiates impl args, equates the goal trait ref with the impl trait ref, and adds impl where-clause and super-outlives obligations before evaluating the candidate continuation.

Assumption matching is split between `fast_reject_assumption` and `match_assumption`. It rejects nonmatching trait clauses by polarity, def id, and argument shape, with a special positive `Sized` to `MetaSized` compatibility path. Matching instantiates the binder, equates the trait ref, and runs the continuation.

Builtin candidates are mostly small guarded paths. Positive-polarity checks dominate auto traits, trait aliases, sizedness, `Copy`/`Clone`, callable traits, tuple, pointee, future/iterator/coroutine traits, `DiscriminantKind`, `Destruct`, `Transmute`, `BikeshedGuaranteedNoDrop`, `Unsize`, and `Field`. Many of them call `probe_builtin_trait_candidate` or `probe_and_evaluate_goal_for_constituent_tys` and add nested goals that represent the builtin impl's implied where-clauses.

`Unsize` assembly normalizes the target type and branches structurally: trait-object upcasting, concrete-to-`dyn` unsizing, array-to-slice unsizing, and struct-tail-field unsizing. Dynamic upcasts elaborate supertraits, check principal/projection/auto-trait compatibility, and add outlives obligations.

`merge_trait_candidates` enforces preference order. In coherence it tries to merge or flounders. Outside coherence it prefers trivial builtin candidates, selected alias bounds for marker traits, non-global parameter environment candidates, then alias bounds, then filters specialized impls and handles the compatibility hack that can prefer builtin trait-object candidates over user impls. Global where-bounds are retained only when they are the only candidates.

## Dependencies
- Depends heavily on `rustc_type_ir` for type representation, interner traits, predicate structures, lang item lookup, type visitation, binder instantiation helpers, structural type kinds, and supertrait elaboration.
- Depends on the local solver crate for `SolverDelegate`, `EvalCtxt`, goal/candidate types, candidate assembly traits, structural builtin trait helpers, probe inspection, and rerun/ambiguity machinery.
- Uses `tracing` for debug, trace, warn, and instrumentation hooks.
- Relies on delegate-provided queries such as `impl_trait_ref`, `impl_polarity`, `predicates_of`, `impl_super_outlives`, `for_each_relevant_impl`, `trait_is_auto`, `trait_is_dyn_compatible`, coroutine classification, unsizing parameters, and lang item lookup.

## Integration Points
- This is the trait-predicate implementation consumed by the generic candidate assembly framework in `solve/assembly`.
- Normalization code integrates through `TraitGoalProvenVia`, allowing projection/normalizes-to solving to reuse the same proof class as a trait goal.
- Structural builtin behavior integrates with `assembly::structural_traits`, especially for auto traits, sizedness, copy/clone, callable extraction, and constituent-type enumeration.
- Object safety and upcasting behavior integrates with trait object predicates, supertrait elaboration, projection bounds, auto trait membership, and region outlives goals.
- Opaque type and coroutine handling integrates with typing modes and rerun tracking to prevent query cycles during analysis and erased modes.

## Risks
- Candidate preference is semantically sensitive. Reordering `merge_trait_candidates` cases can change inference, region constraints, coherence behavior, or normalization choices.
- Auto trait disqualification is intentionally conservative for soundness. Relaxing relevant-impl checks can reintroduce overlap or negative-impl unsoundness.
- Builtin `Unsize` handling has multiple structural cases with projection ambiguity and outlives obligations; small changes can break trait object coercions or struct tail unsizing.
- The `unsound_prefer_builtin_dyn_impl` path is an explicit compatibility hack. Broadening it would increase known unsoundness; removing it may cause compatibility regressions.
- Opaque and coroutine paths rely on rerun/stall logic to avoid cycles. Eagerly revealing opaques or continuing erased coroutine evaluation can trigger fatal query cycles.
- Builtin traits such as `BikeshedGuaranteedNoDrop` and `Field` are tied to library definitions and old solver behavior; updates need synchronization with library/core and rustc_trait_selection.

## Test/Build Signals
- Compile signal is `rustc_next_trait_solver` building with `rustc_type_ir` and solver delegate APIs in sync.
- Trait solver UI tests should cover impl polarity, reservation impls, auto trait leakage, opaque cycle avoidance, coroutine stalling, trait aliases, `Fn`/`AsyncFn`, generators, `Transmute`, `Unsize`, trait-object upcasting, and marker-trait preference.
- Comments name specific regression areas including auto-trait leakage cycle avoidance, default auto traits for extern types, trait-object builtin preference, and old solver compatibility.
- Tracing instrumentation on `merge_trait_candidates` and debug/trace logs can help diagnose candidate selection during solver tests.
