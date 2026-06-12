# Research: sources/rust/compiler/rustc_infer/src/infer/outlives/mod.rs

## Purpose

This file is the outlives module root. It exposes submodules and implements the high-level flow for resolving registered region constraints with normalization, then invoking lexical region resolution.

## Important APIs/data structures

- `explicit_outlives_bounds` extracts region outlives clauses from a `ParamEnv`.
- `InferCtxt::resolve_regions_with_normalize` processes type-outlives obligations, drains region constraints, filters assumptions, runs lexical resolution, and stores final region resolutions.
- `take_and_reset_region_constraints` drains current region constraints for NLL-style consumers.
- `with_region_constraints` gives temporary read access to the current region constraint data.

## Control flow

`resolve_regions_with_normalize` first calls `process_registered_region_obligations`. If normalization fails, it returns a `CannotNormalize` region error. It then takes the region constraint storage, asserts region obligations are empty unless errors tainted the context, and decomposes all constraints into outlives constraints. With `higher_ranked_assumptions` enabled, matching region-region constraints can be filtered out. Finally, it constructs `RegionRelations` from the outlives environment and calls `lexical_region_resolve::resolve`, saving the result into `InferCtxt`.

## Dependencies

The module depends on `OutlivesEnvironment`, `RegionConstraintData`, `UndoLogs`, `ConstraintKind`, `RegionRelations`, `lexical_region_resolve`, and trait-query `OutlivesBound`/`NoSolution` types.

## Integration points

This is the handoff layer between obligation processing and lexical solving. Type checking uses it to finish legacy region inference; NLL mode uses `take_and_reset_region_constraints` instead to translate constraints into its own solver form.

## Risks

The function enforces phase ordering: after lexical resolution, region constraint storage is taken and new unification that needs regions may panic. The decomposition step assumes all equality constraints can be represented as outlives constraints. Assumption filtering is feature-flagged and must preserve soundness for higher-ranked coroutine assumptions.

## Test/build signals

Signals include regionck tests, NLL translation paths using drained constraints, tests for normalization failure in type-outlives predicates, and assertions around snapshot state and double region resolution.
