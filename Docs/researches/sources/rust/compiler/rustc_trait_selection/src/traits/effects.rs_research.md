# Research: sources/rust/compiler/rustc_trait_selection/src/traits/effects.rs

## Purpose

This file evaluates host-effect predicates in the old trait solver, mainly constness-sensitive trait requirements such as `[const] Trait`. It determines when a host effect obligation is satisfied directly by bounds, alias item bounds, built-in rules, selected const impls, or trait aliases, and returns nested obligations needed to justify the result.

## Important APIs/data structures

- `HostEffectObligation<'tcx>` is an `Obligation` over `ty::HostEffectPredicate`.
- `EvaluationFailure` distinguishes `Ambiguous` from `NoSolution`.
- `evaluate_host_effect_obligation` is the dispatcher over all candidate sources.
- `match_candidate` instantiates a candidate host-effect predicate, optionally normalizes it, equates trait refs, and appends nested obligations.
- Candidate evaluators cover param-env bounds, conditionally const alias item bounds, ordinary alias item bounds, built-in impl logic, selected user impls, and trait aliases.
- Built-in helpers implement Copy/Clone, Destruct, and Fn-family const-effect rules.

## Control flow

Evaluation rejects coherence mode and immediately treats an inference-variable self type as ambiguous. It then tries sources in priority order: caller bounds, conditionally const item bounds, item bounds, built-in impls, selected impl candidates, and trait aliases. Any ambiguity stops evaluation; otherwise the first successful source returns nested predicate obligations.

Bound and item-bound matching filter candidates by trait def ID and fast-reject argument unifiability, then probe `match_candidate` to detect exactly one match. Conditionally const alias bounds additionally walk projection/opaque aliases and register the alias's const conditions. Built-in evaluation dispatches by lang item. Copy/Clone decomposes tuples, closures, coroutine witnesses, and selected coroutine cases into constituent type obligations. Destruct decomposes ADTs, fields, arrays/slices/tuples, closures, and const Drop requirements. Fn-family goals accept const function definitions or closures and emit their const conditions. User-defined impl selection requires a const impl header and adds impl const conditions as derived host obligations. Trait aliases expand to their const conditions.

## Dependencies

The file depends on `SelectionContext`, old-solver normalization, `rustc_middle::ty` host-effect predicates, lang items, alias bounds, const conditions, and `rustc_infer` obligation types. It also uses `DeepRejectCtxt`, `elaborate`, and obligation-cause derivation for diagnostics.

## Integration points

Old-solver fulfillment calls `evaluate_host_effect_obligation` from `FulfillProcessor::process_host_obligation`. The returned nested obligations are converted back into pending obligations. The Destruct and Fn logic is explicitly documented as needing to stay in sync with corresponding next-solver logic.

## Risks

Const-trait behavior is feature-sensitive and solver-sensitive. Ambiguity must be preserved when self types or coroutine state are not ready. Built-in decompositions must match language semantics and the next solver; drift can cause old/new solver behavioral differences. Alias-bound normalization and conditionally const rules can accidentally omit required const conditions or overconstrain unrelated aliases.

## Test/build signals

Relevant tests cover const trait impls, `[const] Destruct`, const Drop, const Fn/FnMut/FnOnce, Copy/Clone built-ins, closures, coroutines, trait aliases, conditionally const associated type/opaque bounds, and ambiguity cases involving inference variables. Old/new solver comparison tests are particularly valuable.
