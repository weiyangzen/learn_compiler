# Research: sources/rust/compiler/rustc_trait_selection/src/regions.rs

## Purpose
This file adds trait-selection-aware construction and use of region outlives environments. It normalizes type-outlives bounds when the next trait solver is active and provides region-resolution helpers on `InferCtxt`.

## Important APIs and Data Structures
- `OutlivesEnvironmentBuildExt::new` constructs an `OutlivesEnvironment` with implied bounds.
- `OutlivesEnvironmentBuildExt::new_with_implied_bounds_compat` is the underlying builder and accepts `disable_implied_bounds_hack`.
- `InferCtxtRegionExt::resolve_regions` resolves regions using an environment built from a body id, parameter environment, and assumed well-formed types.
- `InferCtxtRegionExt::resolve_regions_with_outlives_env` delegates to inference region resolution while providing a normalization callback.

## Control Flow
The environment builder iterates caller bounds, extracts type-outlives clauses, and, under the next solver, deeply normalizes each clause before adding it to the bound list. It also takes registered higher-ranked region assumptions, elaborates them, computes implied bound types, and calls `OutlivesEnvironment::from_normalized_bounds`. Region resolution builds or receives that environment, resolves type variables, and uses next-solver deep normalization for types seen by `resolve_regions_with_normalize`; normalization failures become `NoSolution`.

## Dependencies
The module depends on `rustc_infer` outlives environments and region resolution, `rustc_middle::ty` outlives clauses and elaboration, `NoSolution`, and `crate::solve::deeply_normalize` with `ScrubbedTraitError`.

## Integration Points
Opaque type checks use this environment builder to reason about lifetime equality. Borrow checking and type checking can call the `InferCtxtRegionExt` helpers to resolve regions after trait obligations have constrained inference variables. It bridges region inference with trait normalization, which lives in `rustc_trait_selection`.

## Risks
The file contains FIXMEs around normalizing higher-ranked assumptions and elaborating normalized type-outlives obligations into region/type components. Delayed bugs are emitted if normalization of caller bounds fails. The helpers assume non-region inference variables are already constrained before region resolution.

## Test and Build Signals
Lifetime and implied-bound UI tests are the main behavioral signal, especially cases involving associated type normalization in outlives bounds. Next-solver mode should be checked because it changes normalization behavior. Build failures catch extension trait signature drift.
