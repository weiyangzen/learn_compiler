# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/effect_goals.rs

## Purpose

This file implements solving for host effect goals, the constness side of predicates such as `T: const Trait` and `T: [const] Trait`. It adapts the generic trait-candidate assembly machinery to `ty::HostEffectPredicate` and defines how const trait requirements are matched against assumptions, impls, trait aliases, and selected structural builtins.

## Important APIs and Data Structures

- Implements `assembly::GoalKind<D>` for `ty::HostEffectPredicate<I>`, providing trait-like operations such as `self_ty`, `trait_ref`, `trait_def_id`, assumption matching, and builtin candidate hooks.
- Uses `Candidate<I>`, `CandidateSource`, `BuiltinImplSource`, `GoalSource`, `Certainty`, and `NoSolutionOrRerunNonErased` from the solver layer.
- Uses `DeepRejectCtxt` to cheaply reject assumptions or impls whose argument lists cannot unify.
- Uses `HostEffectPredicate::to_host_effect_clause` conversions on trait refs when adding const conditions.
- `compute_host_effect_goal` is the entry point called by the main goal dispatcher.

## Control Flow

The solver first probes whether the underlying ordinary trait goal can be proven. The `proven_via` information from that trait search is passed into `assemble_and_merge_candidates`, so const-effect solving is constrained by the same applicable candidate space.

Assumption matching only accepts host-effect clauses for the same trait where the assumption constness satisfies the goal constness and the trait args may unify. Actual matching instantiates the clause binder with inference variables and equates the goal trait ref with the assumption trait ref.

Impl candidates are accepted only for positive or coherence-reservation impls, and only if `cx.impl_is_const(impl_def_id)` is true. The impl trait ref is instantiated with fresh args, equated with the goal, and both normal predicates and explicit const conditions are added as nested goals.

Alias assumptions are extended for aliases with const conditions. The file elaborates explicit implied const bounds, matches them as alias-bound candidates, then adds the alias const conditions as required nested host-effect goals.

## Dependencies

This file depends on the generic candidate assembly module, especially `GoalKind` hooks and structural builtin helpers. It depends on `SolverDelegate` for all interner-backed queries such as impl metadata, predicates, const conditions, and lang items. It also depends on the eval context for probing, equality, fresh args, nested-goal management, and canonical response construction.

## Integration Points

- Called from `EvalCtxt::compute_goal` when dispatching `ClauseKind::HostEffect`.
- Shares candidate assembly with trait and normalizes-to goals via `assembly::GoalKind`.
- Adds nested goals using `GoalSource::ImplWhereBound`, `GoalSource::AliasBoundConstCondition`, and `GoalSource::Misc`, which feed cycle handling in `eval_ctxt/mod.rs`.
- Uses `ProbeKind::ShadowedEnvProbing` so proof-tree inspection can distinguish the preliminary ordinary trait search.

## Risks

Several builtin hooks are intentionally unreachable or still `todo!` for const effects, including `FnPtr`, `AsyncFn*`, and many structural traits. Calling those paths after language support expands would panic until implemented. Const alias logic is subtle because implied const bounds only hold if alias const conditions hold; missing those nested goals would be unsound. Reservation impls are treated as ambiguous only in coherence, so changes to typing modes or coherence behavior can affect overlap checks.

## Test and Build Signals

The file is generic over `SolverDelegate` and `Interner`, so type-checking validates most API integration. Runtime coverage should include const trait impl selection, alias const bounds, trait aliases with const conditions, structural `Copy`/`Clone` const requirements, and negative cases for non-const impls. Existing comments indicate some builtin const paths are deliberately unsupported, so tests should assert ambiguity or rejection rather than accidental success for those traits.
