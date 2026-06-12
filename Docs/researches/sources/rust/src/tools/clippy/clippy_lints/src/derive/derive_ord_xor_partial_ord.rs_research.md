# Research: sources/rust/src/tools/clippy/clippy_lints/src/derive/derive_ord_xor_partial_ord.rs

## Purpose
This helper implements the `DERIVE_ORD_XOR_PARTIAL_ORD` lint, warning when `Ord` and `PartialOrd` implementations for the same type mix derived and manual implementations.

## Important APIs/Data Structures
The exported API is `pub(super) fn check`, called by `derive/mod.rs`. It receives the impl item, trait reference, self type, ADT HIR ID, and whether the current `Ord` impl is automatically derived.

## Control Flow
The check confirms the current trait is `Ord`, verifies the lint is not fulfilled or allowed on the ADT, then uses `for_each_relevant_impl` to find `PartialOrd` implementations for the same type. If `Ord` and `PartialOrd` differ in derived/manual status and the `PartialOrd` RHS type is the same self type, it emits a diagnostic and points to the `PartialOrd` impl when local.

## Dependencies
It depends on rustc trait lookup, diagnostic/lang items for `Ord` and `PartialOrd`, type argument inspection, `fulfill_or_allowed`, and HIR span lookup.

## Integration Points
The derive dispatcher calls this helper for every trait impl item it inspects. The lint uses the ADT HIR ID for lint-level fulfillment so `allow` attributes on the type can suppress it.

## Risks
The logic is intentionally focused on `impl PartialOrd<Self> for Self`; cross-type `PartialOrd` impls are ignored. Trait lookup and automatic-derive metadata must stay accurate for generated impls.

## Test/Build Signals
Tests should cover derived `Ord` with manual `PartialOrd`, manual `Ord` with derived `PartialOrd`, both derived, both manual, cross-type `PartialOrd`, local note spans, and lint allow attributes on the ADT.
