# Research: sources/rust/src/tools/clippy/clippy_lints/src/derive/derived_hash_with_manual_eq.rs

## Purpose
This helper implements `DERIVED_HASH_WITH_MANUAL_EQ`, warning when a type derives `Hash` but implements `PartialEq` manually, which can violate the hash/equality contract.

## Important APIs/Data Structures
The only exported API is `pub(super) fn check`, called by the derive dispatcher with the trait reference, self type, ADT HIR ID, and current impl's derived status.

## Control Flow
The helper confirms the current trait is `Hash`, finds relevant `PartialEq` impls for the self type, and emits only when the `Hash` impl is automatically derived while the matching `PartialEq<Self>` impl is not. For local manual impls, it attaches a note pointing to the `PartialEq` implementation.

## Dependencies
It uses rustc lang item lookup for equality, diagnostic item lookup for `Hash`, relevant-impl iteration, type argument inspection, and Clippy diagnostic helpers.

## Integration Points
This is invoked from `derive/mod.rs` for every trait impl that belongs to a local ADT. It uses the ADT HIR ID for lint attribution.

## Risks
The check intentionally ignores non-`Self` equality impls. It also relies on automatic-derive metadata; if an impl originates from a macro not marked as automatically derived, classification can affect linting.

## Test/Build Signals
Tests should cover derived hash plus manual equality, both derived, manual hash, generic self types, cross-type `PartialEq`, local note spans, and lint-level suppression.
