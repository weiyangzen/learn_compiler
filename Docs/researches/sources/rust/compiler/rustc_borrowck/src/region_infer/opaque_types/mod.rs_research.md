# Research: sources/rust/compiler/rustc_borrowck/src/region_infer/opaque_types/mod.rs

## Purpose

`opaque_types/mod.rs` coordinates borrowck-time handling of opaque type hidden types. It clones and resolves opaque uses, identifies defining uses, computes definition-site hidden types with member-region restrictions, applies those hidden types back to all uses, handles deferred opaque errors, and improves region names for member-constraint diagnostics.

## Important APIs and Data Structures

- `DeferredOpaqueTypeError` represents invalid args, lifetime mismatches, unexpected hidden regions, and non-defining uses in a defining scope.
- `clone_and_resolve_opaque_types()` snapshots opaque type storage and maps regions/placeholders to NLL vars.
- `compute_definition_site_hidden_types()` computes final hidden types for all defining uses in one body.
- `apply_definition_site_hidden_types()` equates each opaque use with the instantiated final hidden type.
- `handle_unconstrained_hidden_type_errors()` delays or reroutes unexpected hidden-region errors for next-solver typing mode.
- `detect_opaque_types_added_while_handling_opaque_types()` guards against new opaque uses appearing while processing opaques.
- `ToArgRegionsFolder` folds hidden-type regions to captured argument regions or erased existential regions.
- The `InferCtxtExt::infer_opaque_definition_from_instantiation` extension remaps instantiated hidden types to declaration parameters.

## Control Flow

Opaque handling starts by cloning opaque type entries and resolving inference variables. Placeholder regions are converted through `MirTypeckRegionConstraints::placeholder_region`; other regions are mapped through universal regions.

Definition-site computation creates a temporary `RegionCtxt`, collects defining uses by checking `opaque_type_has_defining_use_args`, applies member constraints, then folds every hidden type region back to one of the opaque's captured argument regions. Hidden types are remapped from use-site args to definition parameters and inserted into the shared hidden-type map, merging repeated definitions and reporting mismatches.

Application later instantiates each stored definition-site hidden type with a use's args, replaces erased non-member regions with fresh existential NLL vars, and runs a custom type operation that normalizes and equates the actual hidden type with the expected one. Any generated query region constraints are converted with `ConstraintCategory::OpaqueType`.

## Dependencies

This module depends on `RegionCtxt`, `member_constraints`, `ReverseSccGraph`, `UniversalRegionRelations`, `MirTypeckRegionConstraints`, `fully_perform_op_raw`, trait-selection opaque-type helpers, custom type operations, MIR bodies, `OpaqueTypeKey`, `ProvisionalHiddenType`, and the session diagnostic `LifetimeMismatchOpaqueParam`.

## Integration Points

`root_cx.rs` calls the clone, compute, apply, deferred-error, and detection functions across all bodies in a borrowcheck root. Region inference uses `name_regions_for_member_constraint` for diagnostics. Type checking receives new opaque equality constraints through the same region-constraint pipeline used for normal type operations.

## Risks

The system relies on rechecking all opaque uses after hidden-type computation, so skipping `apply_definition_site_hidden_types` would be unsound. Non-defining use behavior differs between stable and borrowck typing mode. Member-region folding must distinguish actual member regions from erased existential regions inside closure and bivariant alias args. Repeated opaque uses modulo regions can select impls unsoundly if lifetime mismatches are not detected. New opaque uses introduced during handling are treated as delayed bugs because the pipeline does not recursively process them.

## Test and Build Signals

Signals include passing TAIT/RPIT tests with multiple defining uses, non-defining uses in defining scopes, lifetime-parameter mismatches, closures/coroutines in hidden types, next-solver deferred hidden-region cases, and old-solver normalization during opaque equality. Build signals include successful interaction with trait selection custom type ops and `rustc_trait_selection::opaque_types` defining-use validation.
