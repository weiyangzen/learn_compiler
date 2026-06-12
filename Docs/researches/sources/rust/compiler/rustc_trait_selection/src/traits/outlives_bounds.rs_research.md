# Research: sources/rust/compiler/rustc_trait_selection/src/traits/outlives_bounds.rs

## Purpose

This file computes implied outlives bounds for well-formed input types. These bounds let a callee assume region relationships that callers must have proven for argument types to be well formed, such as deriving `T: 'a` from a well-formed `&'a T`.

## Important APIs/data structures

- `OutlivesBound` is re-exported from `rustc_middle::traits::query`.
- `implied_outlives_bounds` canonicalizes a type-in-environment query and instantiates the query response into local inference state.
- `InferCtxtExt::implied_bounds_tys` is the extension method exposed to callers. It maps multiple types into a flat iterator of implied bounds.
- The implementation uses `ImpliedOutlivesBounds`, `OriginalQueryValues`, and `QueryRegionConstraints`.

## Control flow

`implied_outlives_bounds` resolves inference variables in the input type, opportunistically resolves region variables, and asserts that no non-region inference remains. It canonicalizes `param_env.and(ImpliedOutlivesBounds { ty })`, calls the `tcx.implied_outlives_bounds` query, and returns an empty list if the query or response instantiation fails. Successful responses are instantiated with NLL query response handling and region obligations. Placeholder-containing bounds are retained out due to a known issue. Any query region constraints are registered back into the inference context as outlives or equality constraints using a cause based on the body span. The remaining bounds are returned.

`implied_bounds_tys` simply applies this operation to each input type and flattens the resulting vectors.

## Dependencies

The file depends on inference canonicalization, NLL query-response instantiation, opportunistic region resolution, region constraint registration, `ParamEnv`, `Ty`, and local body IDs. It imports only `ObligationCause` from the traits facade.

## Integration points

The extension method is intended for constructing `OutlivesEnvironment` rather than direct ad hoc calls. Region checking and implied-bound setup use it to seed assumptions and constraints derived from well-formed types. Query results come from the compiler's implied-outlives-bounds query provider outside this file.

## Risks

The function intentionally ignores failed query/instantiation results and placeholder-containing bounds, so missed implied bounds are possible in edge cases. It registers region constraints as side effects on the inference context; callers must account for that. The `disable_implied_bounds_hack` flag affects query behavior and must remain aligned with callers that need legacy behavior.

## Test/build signals

Relevant tests include implied outlives bounds for references, ADTs, associated types, higher-ranked cases, unconstrained lifetime variables, placeholder leakage regressions, and region constraint propagation through `OutlivesEnvironment`.
