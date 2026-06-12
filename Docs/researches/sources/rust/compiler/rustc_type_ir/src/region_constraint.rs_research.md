# Research: sources/rust/compiler/rustc_type_ir/src/region_constraint.rs

## Purpose

This file implements the next-generation external region constraint model used by `-Zassumptions-on-binders`. It represents region requirements as boolean formulas, rewrites higher-ranked outlives constraints when exiting universes, and evaluates the resulting constraint enough to distinguish satisfied, unsatisfied, and ambiguous cases.

## Important APIs/data structures

- `Assumptions<I>` stores binder-local outlives facts: `type_outlives`, a transitive `region_outlives` relation, and its inverse.
- `RegionConstraint<I>` is the core formula type. Leaf variants are `Ambiguity`, `RegionOutlives`, `AliasTyOutlivesViaEnv`, and `PlaceholderTyOutlives`; composite variants are `And` and `Or`.
- `RegionConstraint::new_true`, `new_false`, `and`, and `canonical_form` provide boolean construction and normalization into an OR-of-ANDs shape.
- `eagerly_handle_placeholders_in_universe` is the main universe-exit entry point.
- `destructure_type_outlives_constraints_in_root` resolves remaining type-outlives leaves once the complete root assumptions are available.
- `regions_outlived_by`, `regions_outliving`, and `regions_outlived_by_placeholder` are assumption query helpers.
- `max_universe` and `PlaceholderReplacer` detect and rewrite placeholders and inference variables by universe.
- `HigherRankedAliasMatcher` is a local `TypeRelation` implementation for matching higher-ranked alias outlives assumptions.

On non-nightly builds, local stubs for `TransitiveRelation` and `TransitiveRelationBuilder` exist only to keep rust-analyzer-compatible builds compiling; their methods are unreachable for this feature.

## Control flow

`eagerly_handle_placeholders_in_universe` gets the assumptions for a universe, rewrites type-outlives leaves involving that universe, canonicalizes the boolean formula, computes transitive region flows per conjunction, pulls region constraints out to lower universes, and finally calls `evaluate_solver_constraint`.

`compute_new_region_constraints` builds a transitive relation from `RegionOutlives` leaves, drops current-universe variable-only edges that are always satisfiable, and preserves constraints between placeholder-like regions. `pull_region_outlives_constraints_out_of_universe` then turns a current-universe `r1: r2` relation into an OR of lower-universe candidate relations using known upper and lower bounds from `Assumptions`.

For type-outlives leaves, `rewrite_type_outlives_constraints_in_universe_for_eager_placeholder_handling` may expand placeholder-type outlives into region constraints, preserve higher-ranked alias outlives by rebinding escaping placeholders, match assumptions eagerly, or return ambiguity if assumptions are unavailable. In coherence mode, alias outlives adds ambiguity conservatively.

Root handling is simpler: `destructure_type_outlives_constraints_in_root` assumes the full assumption set is known and converts `PlaceholderTyOutlives` and `AliasTyOutlivesViaEnv` into region constraints or ORs of candidate conjunctions.

## Dependencies

The file depends on the shared type IR folding, visiting, relation, and interner traits. It uses `IndexMap`/`IndexSet`, `Binder`, `OutlivesPredicate`, `RegionKind`, `TyKind`, `InferCtxtLike`, `TypingMode`, and `UniverseIndex`. It also uses `tracing` instrumentation and nightly-only stable hashing and transitive-relation support.

## Integration points

The trait solver returns these constraints through `solve::ExternalRegionConstraints::NextGen`. `InferCtxtLike` supplies universe information, placeholder assumptions, binder instantiation, and typing mode. The relation machinery in `relate.rs` is reused by `HigherRankedAliasMatcher` to structurally compare aliases while collecting region equality requirements as paired outlives constraints.

## Risks

The boolean canonicalization enumerates permutations of ORs inside ANDs, so large formulas can grow combinatorially. Several `FIXME(-Zassumptions-on-binders)` comments identify known incompleteness around alias outlives, placeholder-variable lowering, variance in alias matching, and reflexive/static assumption handling. Many paths assert universe ordering or use `unreachable!` for bound/erased regions, so callers must maintain the expected solver invariants. Missing binder assumptions intentionally produces ambiguity rather than false, which preserves soundness but may reduce precision.

## Test/build signals

Important signals are solver and borrow-check tests that exercise higher-ranked outlives, placeholder leak checks, alias outlives via environment assumptions, coherence mode, and `-Zassumptions-on-binders`. A build should cover both nightly feature builds and stable/rust-analyzer-compatible builds to ensure the transitive-relation stubs remain unreachable outside the feature.
