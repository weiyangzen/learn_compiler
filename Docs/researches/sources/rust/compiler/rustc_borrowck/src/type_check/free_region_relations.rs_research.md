# Research: sources/rust/compiler/rustc_borrowck/src/type_check/free_region_relations.rs

## Purpose

`free_region_relations.rs` computes the known outlives/equality relationships among universal regions before full MIR borrow checking. It derives relations from explicit bounds, implied bounds, normalized input/output types, impl header assumptions, and default root relationships, then returns normalized signature types and supporting data for later constraint conversion.

## Important APIs and Data Structures

- `UniversalRegionRelations` stores `UniversalRegions`, a transitive `outlives` relation, and an inverse relation.
- `CreateResult` returns frozen universal-region relations, region-bound pairs, known type-outlives obligations, and normalized input/output types.
- `create()` builds a `UniversalRegionRelationsBuilder` and runs it.
- Query methods include `postdom_upper_bound`, `non_local_upper_bounds`, `non_local_lower_bounds`, `outlives`, `equal`, `regions_outlived_by`, and `known_outlives`.
- `UniversalRegionRelationsBuilder` accumulates transitive relations and `RegionBoundPairs`.

## Control Flow

The builder first adds explicit outlives bounds from the parameter environment. It seeds reflexive relations for every universal region, `'static: 'r` for every region, and every universal region outliving the function-body region.

It then normalizes caller type-outlives obligations as needed, stores known type-outlives predicates, and walks unnormalized input types plus output type. For each signature type it adds implied bounds from the unnormalized form, deeply normalizes the type, records normalization constraints, and adds implied bounds from the normalized form when normalization changed the type. Associated function/const impl header assumed-WF types are also normalized and used for implied bounds.

Buffered query constraints are converted into MIR region constraints using `ConstraintConversion` with internal category, and the final transitive relations are frozen in `CreateResult`.

## Dependencies

This file depends on `BorrowckInferCtxt`, `UniversalRegions`, `MirTypeckRegionConstraints`, `RegionBoundPairs`, transitive relation builders, `OutlivesBound`, `DeeplyNormalize`, `ImpliedOutlivesBounds`, parameter environments, def-kind queries, and `ConstraintConversion`.

## Integration Points

The produced `UniversalRegionRelations` are used by region inference to check whether grown free regions are legal, by closure requirement propagation to find non-local lower/upper bounds, by opaque member constraints to compare captured lifetimes, and by input/output checking to equate MIR locals with normalized signature types.

## Risks

Missing implied bounds can cause region inference to reject valid code or leave normalization-created variables unconstrained. Adding too many relations can mask real lifetime errors. The local vs non-local bound queries drive closure propagation, so relation graph shape affects both soundness and diagnostics. Placeholder-containing implied bounds are currently ignored due to a known issue; changing that requires care.

## Test and Build Signals

Signals include correct behavior for explicit where-clause lifetimes, implied bounds from references and projections, normalized associated types in signatures, impl header WF assumptions, closure propagation through local/non-local bounds, and old/new solver differences in type-outlives normalization.
