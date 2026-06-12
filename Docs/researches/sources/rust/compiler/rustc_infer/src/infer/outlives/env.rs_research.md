# Research: sources/rust/compiler/rustc_infer/src/infer/outlives/env.rs

## Purpose

This file builds and exposes the outlives environment for a type-checking context. It records known free-region relationships, generic-region outlives pairs, normalized type-outlives predicates, and higher-ranked assumptions.

## Important APIs/data structures

- `OutlivesEnvironment<'tcx>` stores `param_env`, `FreeRegionMap`, `RegionBoundPairs`, known type-outlives predicates, and higher-ranked assumptions.
- `RegionBoundPairs<'tcx>` is an `FxIndexSet` of `OutlivesPredicate<GenericKind, Region>`.
- `from_normalized_bounds` is the constructor that turns explicit and extra `OutlivesBound` values into internal maps and sets.
- Accessors expose the free region map, region bound pairs, known type outlives, and higher-ranked assumptions.

## Control flow

Construction starts with an empty `TransitiveRelationBuilder` for free regions and an empty `RegionBoundPairs`. It chains `explicit_outlives_bounds(param_env)` with caller-provided extra bounds. Region-to-param and region-to-alias bounds become generic region-bound pairs. Region-to-region bounds between static, early, and late params enter the transitive relation. Error regions are ignored, region variables are temporarily tolerated for an open FIXME, and unexpected region forms trigger a bug.

## Dependencies

The module depends on `explicit_outlives_bounds`, `FreeRegionMap`, `GenericKind`, `OutlivesBound`, `TransitiveRelationBuilder`, `FxHashSet`, `FxIndexSet`, and core `rustc_middle::ty` types.

## Integration points

`OutlivesEnvironment` is consumed by `resolve_regions_with_normalize`, `process_registered_region_obligations`, and `VerifyBoundCx`. It is the bridge between param-env/outlives query results and the lower-level region solver.

## Risks

The split between `FreeRegionMap`, `RegionBoundPairs`, and `known_type_outlives` is performance-driven and easy to misuse. Region variables in implied bounds are currently ignored rather than rejected, per FIXME, which can hide upstream normalization issues. Free-region relation construction must only include region kinds accepted by `FreeRegionMap`.

## Test/build signals

Signals include implied-bound tests, where-clause lifetime tests, higher-ranked assumption tests, and performance-sensitive regionck tests. There are no local unit tests.
