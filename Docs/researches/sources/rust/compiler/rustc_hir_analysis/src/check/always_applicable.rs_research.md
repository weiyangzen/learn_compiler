# Research: sources/rust/compiler/rustc_hir_analysis/src/check/always_applicable.rs

## Purpose
Checks that `Drop` impls and negative auto-trait impls are general enough to apply to every valid instantiation of the ADT they target. This prevents specialized `Drop` and negative impls that would be unsound or incoherent.

## Important APIs/Data Structures
- `check_drop_impl(tcx, drop_impl_did)` validates positive `Drop` impls.
- `check_negative_auto_trait_impl(tcx, impl_def_id, impl_trait_ref, polarity)` validates negative impls for auto traits.
- `ensure_impl_params_and_item_params_correspond` rejects specialized self-type parameters.
- `ensure_all_fields_are_const_destruct` checks conditionally const `Drop` fields against `[const] Destruct`.
- `ensure_impl_predicates_are_implied_by_item_defn` proves impl predicates from the ADT's own well-formed environment.
- `check_drop_xor_pin_drop` enforces `Drop::drop` versus `Drop::pin_drop` rules.

## Control Flow
`check_drop_impl` rejects negative/reservation polarity, runs orphan checking, requires an ADT self type, validates parameter correspondence, const destructibility, predicate implication, and drop/pin-drop exclusivity. Negative auto-trait checking runs only for negative polarity and auto traits, then performs the same parameter and predicate implication checks for ADTs. Predicate implication builds a non-body inference context, instantiates the ADT parameter environment with impl self args, normalizes impl predicates, registers obligations, evaluates them, and then resolves regions with custom E0367 diagnostics.

## Dependencies
Uses `TyCtxt`, trait and region inference APIs, `ObligationCtxt`, `CheckRegions`, `TypingMode`, lang item `Destruct`, and diagnostic helpers from `crate::errors` and `rustc_errors`.

## Integration Points
Called from HIR analysis/coherence paths for `Drop` and negative auto-trait implementations. It relies on orphan checks, ADT definitions, associated items, feature gates such as `pin_ergonomics`, and HIR generics for suggestions.

## Risks
The code intentionally preserves old diagnostic behavior while using obligation machinery, so refactors can easily regress messages. `Drop::pin_drop` handling is feature-sensitive. The const destructibility path unwraps the `Destruct` lang item and assumes field obligations can be expressed as host-effect predicates.

## Test/Build Signals
Covered indirectly by UI tests for E0366/E0367, `Drop` specialization, negative auto impls, const drop, and pin-drop feature behavior.
