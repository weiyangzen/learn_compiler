# Research: sources/rust-clippy/clippy_lints/src/derive/derived_hash_with_manual_eq.rs

## Purpose
This file implements the helper check for `DERIVED_HASH_WITH_MANUAL_EQ`. It reports types that derive `Hash` while implementing `PartialEq` manually, which can violate the expectation that equality and hashing are consistent.

## Important APIs and Data Structures
- `check(cx, span, trait_ref, ty, adt_hir_id, hash_is_automatically_derived)` is called by the parent derive lint logic.
- It uses the `Hash` diagnostic item and the `PartialEq` language item.
- It iterates relevant trait impls for the target type.

## Control Flow
The check verifies the current trait reference is `Hash`, then searches for `PartialEq` implementations relevant to the same type. It only emits when `Hash` is automatically derived and the matching `PartialEq<Self>` impl is not automatically derived. For local manual `PartialEq` impls, it attaches a note pointing to the implementation.

## Dependencies
The file uses Clippy diagnostics and rustc HIR IDs, trait refs, type queries, implementation iteration, automatic derive metadata, and symbols.

## Integration Points
This is a derive submodule helper, not an independent lint pass. It imports `DERIVED_HASH_WITH_MANUAL_EQ` from the parent `derive` module and relies on that parent to call it while inspecting derive/impl combinations.

## Risks
The check intentionally focuses on same-type `PartialEq<Self>` and derived `Hash`. Cross-type equality impls or blanket impls may be ignored. False positives are possible when manual `PartialEq` exactly matches derived semantics, but the lint flags the maintenance risk.

## Test and Build Signals
Tests should cover derived `Hash` with manual `PartialEq`, both derived, manual `Hash`, cross-type `PartialEq`, local note spans, and generated impls. Build signals include changes in rustc lang item lookup, impl trait ref representation, and automatic derive tracking.
