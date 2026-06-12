# Research: sources/rust/compiler/rustc_infer/src/infer/free_regions.rs

## Purpose

This file models relationships between free regions, meaning named lifetime parameters and `'static`, for lexical region solving. It stores known `a <= b` relationships in a transitive relation and provides helper queries used when region inference needs to compare or combine parameter lifetimes.

## Important APIs/data structures

- `RegionRelations<'a, 'tcx>` pairs a `TyCtxt` with a borrowed `FreeRegionMap` so callers can compute free-region operations without passing both values separately.
- `FreeRegionMap<'tcx>` wraps `TransitiveRelation<Region<'tcx>>`; its invariant is that only free/static regions are stored, not lexical scopes or inference variables.
- `FreeRegionMap::sub_free_regions` tests whether one free region is below another, with special handling for regions equivalent to `'static`.
- `FreeRegionMap::lub_param_regions` computes a least upper bound for two parameter regions using `postdom_upper_bound`, falling back to `'static` when no non-arbitrary bound exists.

## Control flow

`RegionRelations::new` is a small constructor and `lub_param_regions` delegates directly to the map. The main query path is `sub_free_regions`: it asserts both arguments are free, recognizes the special case where the super-region is `'static` or equivalent to it, and otherwise asks the transitive relation. LUB computation first handles equality, then asks the transitive relation for a postdominating upper bound, using `'static` as the conservative answer when the relation cannot choose.

## Dependencies

The file depends on `rustc_data_structures::transitive_relation::TransitiveRelation` for closure queries, `rustc_middle::ty::{Region, TyCtxt}` for compiler region identity, and `tracing::debug` for LUB diagnostics.

## Integration points

`FreeRegionMap` is built by the outlives environment and consumed through `RegionRelations` by lexical region resolution. The LUB and subregion checks are central when resolving `ReEarlyParam` and `ReLateParam` concrete regions in `lexical_region_resolve`.

## Risks

The correctness of `sub_free_regions` depends on the invariant that only free/static regions are inserted. If a non-free region reaches this map, assertions or incorrect ordering would follow. The `'static` equivalence fast path is subtle: removing it would make bounds like `r_b: 'static` fail to imply that arbitrary `r_a <= r_b`. LUB fallback to `'static` is conservative but can produce broader inferred lifetimes and affect diagnostics.

## Test/build signals

There are no local unit tests in this file. Build signals come from downstream type-checking and regionck tests that exercise parameter lifetime bounds, implied outlives relations, and diagnostics for ambiguous lifetime LUBs.
