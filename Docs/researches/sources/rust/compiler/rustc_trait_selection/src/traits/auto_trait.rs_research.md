# Research: sources/rust/compiler/rustc_trait_selection/src/traits/auto_trait.rs

## Purpose
This file computes best-effort synthesized auto-trait information for rustdoc and external tools. Given a type and an auto trait, it determines whether an explicit impl exists, a negative impl applies, or a positive synthesized impl can be described with user-facing bounds and region data.

## Important APIs and Data Structures
- `RegionTarget` and `RegionDeps` model region variables and concrete regions in a dependency graph.
- `AutoTraitResult<A>` reports `ExplicitImpl`, `PositiveImpl(A)`, or `NegativeImpl`.
- `AutoTraitInfo` contains the final user-displayable param environment, region constraint data, and a map from region vids to concrete regions.
- `AutoTraitFinder::find_auto_trait_generics` is the top-level API.
- Helper methods include `evaluate_predicates`, `add_user_pred`, `map_vid_to_region`, `is_param_no_infer`, `is_of_param`, `is_self_referential_projection`, `evaluate_nested_obligations`, and `clean_pred`.

## Control Flow
`find_auto_trait_generics` first checks positive and negative explicit user-defined impls; explicit impls take priority. It then creates a fresh inference context and calls `evaluate_predicates` twice, because newly discovered param-env bounds can make later projection bounds visible. After collecting bounds, it registers the target auto-trait obligation, evaluates obligations as a sanity check, processes region obligations through an `OutlivesEnvironment`, extracts region constraints, maps vids to regions, and calls the supplied callback with `AutoTraitInfo`.

`evaluate_predicates` runs a queue of trait predicates through `SelectionContext`. Successful selections contribute nested obligations. `Unimplemented` on a generic parameter is treated as a needed bound and added back to the user environment; other unimplemented cases make the auto trait negative. Nested obligation handling queues trait predicates, adds suitable projection predicates as displayable bounds, tries projection/unification to detect impossible cases, registers region/type outlives constraints, evaluates const equality, and ignores predicates that cannot usefully become user bounds.

## Dependencies
The module depends on the broader `traits` module via `super::*`, selection and projection machinery, `rustc_infer` region constraints and opaque-type behavior, `OutlivesEnvironmentBuildExt`, `TypeFreshener`, constant evaluation, and the typed diagnostic `UnableToConstructConstantValue`.

## Integration Points
Rustdoc and tooling call `AutoTraitFinder` to present synthesized `Send`, `Sync`, and other auto-trait impl conditions. The result uses regular trait selection and obligation processing but adapts failures into inferred where-clauses instead of immediate compiler errors.

## Risks
The file warns that this support is unstable and intended for rustdoc/tools. It deliberately differs from normal fulfillment by turning some `Unimplemented` results into new param-env bounds. Selection caches are worked around by rebuilding/clearing context assumptions through repeated evaluation. Projection handling is complex: projection errors can imply a negative impl, while ambiguous projections may already have supplied enough bounds. Region predicate de-duplication prefers stricter HRTB-like bounds to avoid confusing selection.

## Test and Build Signals
Rustdoc output tests for auto-trait impls are the primary signal. Compiler trait tests involving explicit negative impls, generic parameters, projection bounds, region constraints, and const equality also matter. Panics in sanity fulfillment or unexpected projection results indicate broken synthesized-bound logic.
