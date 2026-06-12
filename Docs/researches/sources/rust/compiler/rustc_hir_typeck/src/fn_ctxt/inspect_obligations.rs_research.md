# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/inspect_obligations.rs

## Purpose

`inspect_obligations.rs` provides small inspection utilities for ambiguous or pending trait obligations in the current `FnCtxt`. It answers two targeted questions needed by type fallback and diagnostics:

- Which pending obligations are blocked on a specific unconstrained self type inference variable?
- Which float inference variables appear in pending `From<{float}> for f32` obligations and should participate in the special f32 fallback behavior?

The file supports both the old trait solver path, where pending obligations can be inspected directly, and the next trait solver path, where proof-tree inspection is used to find nested obligations and fallback-relevant goals.

## Important APIs and Data Structures

- `FnCtxt::obligations_for_self_ty` returns `PredicateObligations` whose trait/projection self type is unified with a given `ty::TyVid`.
- `FnCtxt::predicate_has_self_ty` checks whether a predicate is a trait or projection predicate whose self type matches an expected root inference variable.
- `FnCtxt::type_matches_expected_vid` shallow-resolves a type and compares ty-var roots.
- `FnCtxt::obligations_for_self_ty_next` implements the same query for the next solver by visiting proof trees for each pending obligation.
- `FnCtxt::from_float_for_f32_root_vids` returns an `UnordSet<ty::FloatVid>` containing root float inference variables found in `From<{float}> for f32` obligations.
- `FnCtxt::predicate_from_float_for_f32_root_vid` identifies positive `From` trait predicates whose self type is `f32` and whose source argument is a float inference variable.
- `NestedObligationsForSelfTy` is a `ProofTreeVisitor` that collects nested goals related to a target self type.
- `FindFromFloatForF32RootVids` is a `ProofTreeVisitor` that finds fallback-relevant float variables in proof trees.

## Control Flow

`obligations_for_self_ty` branches on `self.next_trait_solver()`. In the old solver path, it gets the root of the requested `TyVid`, copies pending obligations from the fulfillment context, and retains only those whose predicates directly mention the same root self type. Only trait and projection clauses are considered; other predicate kinds return false.

In the next solver path, `obligations_for_self_ty_next` iterates pending obligations, converts each to a solver goal, and visits its proof tree with `NestedObligationsForSelfTy`. The visitor skips goals that certainly hold, records goals whose predicate has the target self type, and recurses only into a unique applicable candidate. After visiting, collected predicates are resolved as much as possible and entries containing placeholders are removed.

`from_float_for_f32_root_vids` similarly branches by solver. The old path looks up the `From` lang item and directly filters pending obligations through `predicate_from_float_for_f32_root_vid`. The next solver path visits each pending obligation proof tree with `FindFromFloatForF32RootVids`; that visitor records matching goals immediately, otherwise recurses into a unique applicable candidate inside a commit-if-ok probe only when traversal discovers at least one new vid.

Both proof-tree visitors use intentionally low `InspectConfig::max_depth` values to avoid pathological proof-tree growth.

## Dependencies

The file depends on:

- `FnCtxt` inference helpers such as `next_trait_solver`, `root_var`, `root_float_vid`, `shallow_resolve`, `resolve_vars_if_possible`, and `visit_proof_tree`.
- The fulfillment context's `pending_obligations` queue.
- `rustc_middle::ty` predicate, clause, trait, projection, float, and inference-variable types.
- `rustc_infer::traits` obligations and obligation causes.
- `rustc_trait_selection::solve::inspect` proof-tree inspection APIs, including `ProofTreeVisitor`, `InspectGoal`, `InspectConfig`, and `InferCtxtProofTreeExt`.
- `rustc_trait_selection::solve::Certainty` to avoid descending into goals that are already certainly true.
- The `From` lang item from `TyCtxt::lang_items`.
- `UnordSet` for deterministic-agnostic collection of float vids.

## Integration Points

These helpers are implemented directly on `FnCtxt`, making them available to the surrounding type-checking and fallback logic. The self-type obligation inspection is intended for situations where a type variable remains unconstrained but pending obligations reveal a likely callable or trait-driven constraint. The float fallback inspection feeds the special case documented in the file: `From<{float}> for f32` should cause the source float variable to be considered for f32 fallback.

The next-solver implementation integrates with proof-tree inspection rather than depending only on top-level pending obligations. This allows it to discover nested obligations beneath a unique applicable candidate, such as obligations introduced by selecting an impl.

## Risks

The direct predicate matching only recognizes trait and projection predicates. If future relevant constraints are represented through other predicate kinds, these helpers will miss them unless expanded.

The next-solver visitors intentionally use bounded depths (`5` for self-type nested obligations and `3` for float fallback). This avoids hangs, but it means deeply nested relevant goals can be missed by design.

The proof-tree traversal recurses only through unique applicable candidates. Ambiguous candidate sets are skipped, so behavior is conservative but may lose diagnostic/fallback information in ambiguous cases.

Filtering out predicates with placeholders in `obligations_for_self_ty_next` prevents leaking placeholder-containing obligations, but it can also discard potentially informative obligations after proof-tree inspection.

The float fallback logic depends on the exact shape of a positive `From` trait predicate with `f32` as self type and a source argument at index 1. Any change to trait encoding or fallback policy would need corresponding updates.

## Test and Build Signals

Relevant tests include type inference and fallback cases involving ambiguous trait obligations, callable/generic self type inference, the next trait solver, projection obligations, nested impl obligations, and float fallback through `Into`/`From` patterns ending in `f32`.

Because this file affects subtle fallback behavior, good signals are not just successful builds but absence of inference regressions in UI tests for ambiguous method calls, closure/callable inference, numeric fallback, next-solver proof-tree inspection, and cycle/pathological solver cases that validate the depth limits.
