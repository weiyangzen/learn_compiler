# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/placeholder_relation.rs

## Purpose

This file reports a focused diagnostic when two placeholder lifetimes fail a declared lifetime-parameter relation. It handles the case where a `RelateRegionParamBound` origin says one higher-ranked or placeholder lifetime must outlive another, but the relation is not satisfied.

## Important APIs/data structures

- `NiceRegionError::try_report_placeholder_relation` is the only entry point.
- It matches `RegionResolutionError::ConcreteFailure(SubregionOrigin::RelateRegionParamBound(...), sub_placeholder, sup_placeholder)`.
- It destructures `RePlaceholder(ty::Placeholder { bound: ty::BoundRegion { kind, .. }, .. })` to inspect bound region names.
- It emits `PlaceholderRelationLfNotSatisfied` in variants that include both lifetimes, one lifetime, no names, or only the primary span.

## Control flow

The function first requires a concrete failure whose origin is `RelateRegionParamBound` and whose sub and sup regions are both placeholders. It then converts each placeholder's `BoundRegionKind` into an optional definition span and symbol. Named bound regions produce `def_span` and `item_name`; anonymous and closure environment regions do not. `NamedForPrinting` is treated as a bug because this diagnostic expects semantic bound-region data, not a display-only placeholder. The final diagnostic variant is chosen from the available spans and symbols so the emitted message can be as specific as possible while still handling anonymous placeholders.

## Dependencies

This file depends on interned placeholder region shapes from `rustc_middle::ty`, diagnostic creation through `Diag`, and the structured diagnostic enum in `crate::errors`. It also depends on `TyCtxt` access via `NiceRegionError::tcx` to recover spans and symbols for named bound regions.

## Integration points

`mod.rs` calls this reporter in the NLL-compatible nice region path after placeholder trait conflict handling. It is narrower than `placeholder_error.rs`: this file focuses on lifetime parameter bounds rather than trait-ref placeholder mismatches.

## Risks

The diagnostic only fires for the exact `ConcreteFailure` plus `RelateRegionParamBound` shape. If relation failures are represented as `SubSupConflict` or through another origin, this reporter will not apply. Anonymous placeholders produce less precise diagnostics because there is no named lifetime span to point at. The `bug!` on `NamedForPrinting` is correct for current assumptions but would become fragile if pretty-print-only region kinds leaked into real placeholder relations.

## Test/build signals

Tests should exercise named versus named placeholder relation failures, anonymous placeholder relation failures, and mixed availability of spans and symbols. Build signals are successful pattern matching against current `RePlaceholder` internals and construction of every `PlaceholderRelationLfNotSatisfied` variant.
