# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/opaque_types/region_ctxt.rs

## Purpose

`region_ctxt.rs` defines a slim region-inference context used only while computing opaque type hidden types. It reconstructs enough SCC, annotation, universal relation, and region-value state to apply member constraints without mutating the main `RegionInferenceContext`.

## Important APIs and Data Structures

- `RegionCtxt<'a, 'tcx>` stores the borrowck inference context, frozen region definitions, universal-region relations, constraint SCCs, SCC annotations, reverse SCC graph, and SCC region values.
- `RegionCtxt::new()` builds the temporary graph state from `MirTypeckRegionConstraints`.
- `representative()` returns the annotated representative for a region's SCC.
- `max_placeholder_universe_reached()` exposes placeholder-universe reachability for member-constraint bailouts.
- `universal_regions()` and `eval_equal()` provide the queries needed by opaque hidden-type folding.

## Control Flow

Construction clones outlives constraints, creates region definitions from universal regions, computes SCCs with annotations, rewrites placeholder outlives constraints if required, and recomputes SCCs when new constraints were added. It then creates `RegionValues` over SCCs and seeds only free regions with their own universal-region element. Liveness and placeholder elements are intentionally ignored for this opaque-specific use.

The reverse SCC graph is computed after SCC construction so member constraints can ask which universal regions are upper bounds for a member SCC. Equality checks compare SCC identity first, then test whether each SCC's universal-region value is covered by outlives-compatible regions in the other.

## Dependencies

This file depends on `BorrowckInferCtxt`, `MirTypeckRegionConstraints`, placeholder handling helpers (`region_definitions`, `SccAnnotations`, and `rewrite_placeholder_outlives`), `ConstraintSccs`, `RegionValues`, `ReverseSccGraph`, `UniversalRegionRelations`, and the main `region_infer` region metadata types.

## Integration Points

`opaque_types/mod.rs` creates `RegionCtxt` during `compute_definition_site_hidden_types`, and `member_constraints.rs` mutates its `scc_values` while selecting captured lifetime arguments. The context provides `nll_var_to_universal_region` and `ToArgRegionsFolder` with representative/equality information.

## Risks

This context deliberately omits liveness and placeholder values, so it must stay scoped to opaque member-region reasoning. Placeholder rewriting must be kept aligned with the main region inference path; otherwise opaque hidden-type computation and final region solving can disagree. Equality based on universal-region values is sufficient for this use but should not be treated as a full substitute for main solver equality.

## Test and Build Signals

Signals include successful opaque-type hidden-type inference in functions with placeholder constraints, higher-ranked lifetimes, and captured universal regions. Debug assertions or regressions would likely appear as unexpected hidden-region errors, nondeterministic opaque lifetime naming, or mismatches between computed hidden types and later opaque equality checks.
