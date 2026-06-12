# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/eval_ctxt/solver_region_constraints.rs

## Purpose

This file implements next-generation region constraint handling used by the `-Zassumptions-on-binders` path. It computes placeholder assumptions for binder universes, eagerly handles placeholders when forming responses, and destructures type-outlives constraints into region-constraint expressions.

## Important APIs and Data Structures

- `region_assumptions_for_placeholders_in_universe` computes `Assumptions<I>` for placeholders introduced in a universe.
- `eagerly_handle_placeholders` rewrites the delegate's solver region constraint by processing universes above the query input universe.
- `destructure_type_outlives`, `destructure_components`, `destructure_component`, and `destructure_alias_outlives` convert type-outlives predicates into `RegionConstraint<I>` trees.
- Uses `RegionConstraint` variants such as `RegionOutlives`, `And`, `Or`, `Ambiguity`, `PlaceholderTyOutlives`, and `AliasTyOutlivesViaEnv`.
- Uses `TransitiveRelationBuilder` from either `rustc_data_structures` on nightly or `rustc_type_ir::region_constraint` otherwise.

## Control Flow

When entering a binder with assumptions enabled, the eval context visits the binder value and collects well-formedness goals for each type and const. If any requirement contains non-region inference, assumption computation returns `None` to avoid incomplete elaboration. Otherwise, the code elaborates clauses, filters clauses whose maximum universe matches the binder universe, records region-outlives assumptions in a transitive relation, and stores type-outlives assumptions separately.

Before returning a canonical response, `eagerly_handle_placeholders` obtains the current solver region constraint from the delegate and processes universes from the largest down to one above the input universe. It overwrites the delegate constraint with the processed result, then maps false constraints to `NoSolution`, ambiguous constraints to ambiguous certainty, and true constraints to yes.

For `T: 'r`, `destructure_type_outlives` pushes outlives components of `T` and converts each component. Plain regions become direct outlives constraints, placeholders become placeholder type-outlives constraints, aliases are expanded into an OR of declared item bounds, environment assumptions, and recursively computed alias components.

## Dependencies

The file depends on `rustc_type_ir::outlives` for component extraction and declared alias bounds, `rustc_type_ir::elaborate` for implied-bound expansion, `region_constraint` utilities for placeholder handling, and `EvalCtxt` well-formed goal generation.

## Integration Points

- Called from `EvalCtxt::enter_forall_with_assumptions` to attach placeholder assumptions to a new universe.
- Called from type and region outlives goal computation in `solve/mod.rs`.
- Called during canonical response construction in `EvalCtxt::evaluate_added_goals_and_make_canonical_response`.
- Feeds `ExternalRegionConstraints::NextGen` in `compute_external_query_constraints`.

## Risks

The implementation is explicitly feature-gated behavior and contains FIXME notes about missing normalization. Returning `None` when non-region inference appears avoids incorrect failures but reduces precision. Alias outlives destructuring intentionally includes multiple candidate classes as an OR; changing the composition can affect both completeness and soundness. Placeholder handling currently occurs when computing the final response rather than when exiting binders, which may change future integration points.

## Test and Build Signals

Tests should cover binder assumptions, placeholder outlives lifting, alias item bounds, alias environment assumptions, unresolved inference ambiguity, and false region constraints. Build signals include conditional compilation across nightly and non-nightly transitive relation builders.
