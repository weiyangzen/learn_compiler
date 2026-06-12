# Research: sources/rust/compiler/rustc_infer/src/infer/relate/higher_ranked.rs

## Purpose
This file provides helper methods on `InferCtxt` for relating higher-ranked binders. It instantiates bound lifetimes, types, and consts as placeholders in fresh universes and exposes leak checking for constraints involving those placeholders.

## Important APIs/Data Structures
`enter_forall_and_leak_universe` replaces bound variables in a `ty::Binder` with placeholder regions, types, and consts in a newly created universe. `enter_forall` wraps that operation around a closure and is the preferred API for higher-ranked subtyping. `leak_check` delegates to `RegionConstraintCollector::leak_check` and can limit its search to a `CombinedSnapshot`.

## Control Flow
When a binder has no escaping bound variables, `enter_forall_and_leak_universe` returns the skipped value directly. Otherwise it creates a new universe, builds a `FnMutDelegate` for region/type/const placeholders, and uses `tcx.replace_bound_vars_uncached`. `enter_forall` invokes that replacement and immediately calls the caller's closure with the instantiated value. `leak_check` short-circuits when leak checking is disabled by session options or inference context flags, then delegates to region constraints with the outer universe and current universe.

## Dependencies
The implementation depends on `rustc_middle::ty` binder and placeholder machinery, `TypeFoldable`, `TypeVisitableExt`, and the snapshot type `CombinedSnapshot`. It also reads session unstable options through `TyCtxt`.

## Integration Points
`TypeRelating::binders` uses `enter_forall` to check higher-ranked subtype, supertype, and equality relationships. Region constraints produced while relating instantiated binders are later inspected by leak checking and region solving.

## Risks
The file explicitly notes that placeholders created by `enter_forall` are not prevented from escaping the closure; leak checking and later region checking must catch invalid uses. Disabling leak checking shifts responsibility to later region analysis, so regressions may appear in borrow-check or higher-ranked trait bound diagnostics.

## Test/Build Signals
Signals include HRTB subtyping tests, placeholder/universe borrow-check tests, leak-check UI coverage, and any tests using `-Zno-leak-check`. A crate build alone only verifies API compatibility.
