# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/bound_region_errors.rs

## Purpose

This file reports higher-ranked lifetime and bound-region errors discovered during MIR borrow checking. It records why a new universe was created, reruns or interprets the relevant type operation when possible, and converts placeholder-region failures into diagnostics that point at the underlying obligation, normalization, user type ascription, opaque type instantiation, or type relation.

The file exists to recover good error messages from errors that otherwise appear as abstract universe/placeholder conflicts in region inference.

## Important APIs/Data Structures

- `UniverseInfo<'tcx>` records why a universe exists:
  - `RelateTys { expected, found }` for relating binder-bearing types.
  - `TypeOp(Rc<dyn TypeOpInfo<'tcx>>)` for canonical type operations.
  - `Other` as a fallback.
- `UniverseInfo::report_erroneous_element` dispatches reporting for a placeholder that erroneously contains an element.
- `ToUniverseInfo<'tcx>` converts type-checking operations into `UniverseInfo`, attaching the base universe.
- `TypeOpInfo<'tcx>` abstracts diagnostic recovery for type operations. It provides `fallback_error`, `base_universe`, `nice_error`, and a default `report_erroneous_element`.
- Query wrappers `PredicateQuery`, `NormalizeQuery`, `DeeplyNormalizeQuery`, and `AscribeUserTypeQuery` implement `TypeOpInfo` for specific canonical type-op goals.
- `crate::type_check::InstantiateOpaqueType<'tcx>` also implements `TypeOpInfo`, using stored region constraints from opaque type instantiation.
- `try_extract_error_from_fulfill_cx` and `try_extract_error_from_region_constraints` convert obligation/region constraints into `NiceRegionError` diagnostics or type mismatch explanations.

## Control Flow

When a placeholder conflict is reported, `UniverseInfo::report_erroneous_element` chooses the diagnostic route. Relating two types immediately emits a mismatched-types diagnostic with `TypeError::RegionsPlaceholderMismatch`. Type operations delegate to their `TypeOpInfo`; unknown origins emit a higher-ranked subtype fallback.

`TypeOpInfo::report_erroneous_element` adjusts placeholder and error placeholder universes relative to the operation's `base_universe`. If the placeholder universe cannot be adjusted, it emits the fallback diagnostic. Otherwise it constructs adjusted placeholder regions, asks the operation for a nice error, and buffers either that diagnostic or the fallback.

For predicate and normalization queries, the nice-error path rebuilds an inference context from the canonical query, registers or reruns the relevant operation, evaluates obligations, extracts region constraints, and then searches for the constraint that forced some region to be below the placeholder. Ascribe-user-type reruns the ascription operation with the original span. Opaque type instantiation uses the saved region constraints instead of rerunning the query because the original borrow-checking inference context has already taken them.

`try_extract_error_from_region_constraints` first computes the placeholder universe, then scans outlives constraints looking for an exact placeholder-superregion culprit and then a looser placeholder-equivalent culprit. It builds a `RegionResolutionError` variant depending on whether an explicit error region was known and whether the culprit is a region variable. It then tries `NiceRegionError::try_report_from_nll`; if that fails for subtype origins, it falls back to a type-error explanation.

## Dependencies

The file depends on inference-region structures from `rustc_infer`, canonical type-op goal types from `rustc_infer::traits::query`, type system structures from `rustc_middle::ty`, trait obligation machinery from `rustc_trait_selection`, and type-op helpers from `rustc_traits`. Diagnostics are buffered through `MirBorrowckCtxt` and use session diagnostic types such as `HigherRankedLifetimeError` and `HigherRankedSubtypeError`.

## Integration Points

This is tied into MIR type checking and region inference through `UniverseInfo` values stored when universes are created. Type-checking code can implement `ToUniverseInfo` for operations that introduce placeholders, allowing borrowck to later recover operation-specific diagnostics.

It integrates with obligation fulfillment by rebuilding canonical queries with `TyCtxtInferExt::build_with_canonical`, with trait selection through `ObligationCtxt`, and with region diagnostic rendering through `NiceRegionError`. The opaque type path is an integration point with `crate::type_check::InstantiateOpaqueType`, which must preserve region constraints and base universe metadata for later reporting.

## Risks

The most important risk is incorrect universe adjustment. The code subtracts the type operation's base universe from placeholder universes; an off-by-one or missing base universe would produce confusing or wrong diagnostics. The opaque type implementation unwraps `base_universe` and `region_constraints`, so callers must populate those fields before diagnostics run.

The nice-error path relies on rerunning type operations closely enough to reproduce the relevant constraint. Normalization has an explicit FIXME noting that the diagnostic rerun does not perfectly share the production query behavior. Constraint scanning is heuristic: it chooses the first matching outlives culprit, so changes in constraint ordering may alter diagnostics without changing type-checking semantics.

## Test/Build Signals

Build signals include trait implementation compatibility for canonical query goal types, inference APIs, and `RegionConstraintData` layout. Any changes to constraint kinds, universe APIs, or `NiceRegionError` constructors are likely to surface here.

Test signals are UI tests for higher-ranked trait bound errors, placeholder lifetime mismatches, normalization failures involving binders, opaque `impl Trait` lifetime errors, and user type ascription lifetime failures. Good regression tests should check both the primary diagnostic and whether the fallback higher-ranked lifetime message is avoided when a nicer region error can be extracted.
