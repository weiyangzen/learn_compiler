# Research: sources/rust/compiler/rustc_middle/src/ty/visit.rs

## Purpose
This file provides region and late-bound-region traversal helpers for `TyCtxt`. It specializes generic type visiting to answer common questions about free regions and constrained or referenced late-bound regions.

## Important APIs/data structures
`TyCtxt::for_each_free_region`, `all_free_regions_meet`, and `any_free_region_meets` expose callback-style traversal over regions that are free relative to the current binder depth. `collect_constrained_late_bound_regions` and `collect_referenced_late_bound_regions` collect `BoundRegionKind` values from a `Binder`. Internally, `RegionVisitor` tracks an `outer_index`, and `LateBoundRegionsCollector` tracks `current_index`, collected regions, and whether only constrained regions should be considered.

## Control flow
Free-region traversal starts with `outer_index = INNERMOST`. Entering a binder shifts the index in, leaving shifts it back out. A bound region whose de Bruijn index is inside the current traversed binders is skipped; all other regions are passed to the callback. Type visiting prunes nodes without `HAS_FREE_REGIONS`.

Late-bound collection strips the binder, optionally expands free alias types for constrained collection, then visits the value. In constrained mode, projection, inherent, and opaque aliases are ignored because their inputs might not constrain the normalized result; unevaluated const inputs are also ignored.

## Dependencies
The file depends on `TypeVisitable`, `TypeVisitor`, `TypeFoldable`, binder/de Bruijn machinery, type flags, free alias expansion from `ty::util`, and `FxIndexSet`.

## Integration points
These helpers are used by type checking, trait solving, higher-ranked type handling, implied bounds, and diagnostics that need to know which regions are free or late-bound. They provide the region-sensitive traversal behavior that generic visitors cannot infer from local structure alone.

## Risks
Binder depth accounting is subtle; incorrect shifts can classify bound regions as free or miss free regions. Constrained-region collection deliberately ignores some alias and const inputs, so callers must choose between constrained and referenced collection based on their semantic need.

## Test/build signals
Useful tests involve higher-ranked trait bounds, late-bound lifetimes in function signatures, projections with lifetimes, type aliases, unevaluated consts carrying lifetimes, and diagnostics that report or instantiate higher-ranked regions.
