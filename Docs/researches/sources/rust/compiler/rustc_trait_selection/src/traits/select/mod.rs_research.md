# Research: sources/rust/compiler/rustc_trait_selection/src/traits/select/mod.rs

## Purpose

`select/mod.rs` implements the old trait solver's selection and evaluation engine. It finds candidates for trait obligations, evaluates whether they may or must apply, handles recursion and coinductive cycles, caches selection/evaluation results, chooses among competing candidates, and exposes the `SelectionContext` used by fulfillment, coherence, projection, and diagnostics.

## Important APIs and Data Structures

- `SelectionContext` owns the inference context, stack freshener, optional intercrate ambiguity tracking, and `TraitQueryMode`.
- Public entry points are `SelectionContext::new()`, `with_query_mode()`, `select()`, `poly_select()`, `evaluate_root_obligation()`, and intercrate ambiguity tracking methods.
- `SelectionCandidateSet` stores assembled candidates plus an ambiguity flag; assembly is delegated to the sibling `candidate_assembly` module.
- `TraitObligationStack` and `TraitObligationStackList` track recursive trait evaluation, freshened predicates, depth, DFN, and cycle reachability.
- `ProvisionalEvaluationCache` stores stack-dependent coinductive results during auto-trait and well-formedness cycles.
- `IntercrateAmbiguityCause` carries downstream, upstream, and reservation-impl notes for coherence diagnostics.
- `ProjectionMatchesProjection` and `AutoImplConstituents` are helper result/data types used by projection matching and auto trait decomposition.

## Control Flow

`select()` delegates to the next trait solver when enabled; otherwise it wraps a non-higher-ranked obligation and calls `poly_select()`. `poly_select()` obtains a candidate with `select_from_obligation()` and then confirms it through `confirmation.rs`.

Candidate selection begins by pushing a root `TraitObligationStack`, checking recursion limits and caches, then calling `candidate_from_obligation_no_cache()`. That path first rejects coherence-unknown obligations, assembles candidates, filters polarity/reservation impls, evaluates candidates when more than one remains, and calls `winnow_candidates()` to choose a preferred candidate or return ambiguity. Winnowing prioritizes built-in `Sized`, deduplicated where-bounds, alias bounds, object/upcast candidates, specialization-preferred impls, and finally unique remaining candidates while preserving ambiguity when inference variables make a choice unsafe.

Evaluation recursively handles all predicate kinds. Trait predicates recurse through selection/evaluation with stack and cache tracking. Projection predicates call projection-and-unify, WF predicates use a separate coinductive term stack, host-effect predicates call the effects module, const predicates call const-evaluatable logic, and region predicates become modulo-region results. Evaluation happens in inference probes so candidate testing can discard side effects, then leak checks and region/opaque side effects downgrade certainty.

## Dependencies

This module depends on `rustc_middle::traits::select` candidate/result types, `rustc_middle::ty` predicates and typing modes, `rustc_infer` unification/leak-check APIs, dep-graph anonymous tasks, coherence knowability checks, projection unification, normalization, effects, WF obligation generation, const-evaluatable checks, and utility helpers such as `sizedness_fast_path()` and closure trait-ref construction. Its sibling modules `_match`, `candidate_assembly`, and `confirmation` provide fresh-var matching, candidate creation, and candidate confirmation.

## Integration Points

Fulfillment and query code use `select()`/`poly_select()` to turn obligations into `Selection` results. Coherence uses selection in `TypingMode::Coherence`, including `enable_tracking_intercrate_ambiguity_causes()` and `take_intercrate_ambiguity_causes()` for better overlap diagnostics. Projection logic calls `match_projection_projections()` and uses projection-cache completion. Specialization uses candidate evaluation and `tcx.specializes()` during winnowing. Builtin and auto trait behavior is shared with `confirmation.rs` through helper methods for sizedness, copy/clone conditions, constituent types, and impl/trait obligations.

## Risks

The largest risks are unsound caching, accidental inference from ambiguous candidates, and incorrect cycle handling. Global caches must not be used when inference vars, coherence mode, or locally defining opaque types can affect results. Coinductive cycles require provisional caching and stack-depth invalidation; treating inductive cycles as OK would accept invalid trait proofs, while rejecting valid coinductive cycles hurts auto traits and WF. Winnowing intentionally encodes compatibility choices, so reordering candidates can change diagnostics or inference. Recursion-limit handling differs between standard and canonical query modes, and overflow must not be cached globally in a way that hangs or poisons later queries.

## Test and Build Signals

Primary signals are successful compiler build and trait-selection UI suites covering ambiguity, specialization, auto traits, marker traits, reservation impls, object candidates, alias bounds, WF recursion, projection cycles, const generics, opaque types, and coherence overlap diagnostics. Incremental tests are important because candidate/evaluation caches store dep-node indices. Failures may appear as changed E0277/E0283 diagnostics, unexpected ambiguity, overflow differences, ICEs in cycle/cache code, or performance regressions from lost cache hits.
