# Research: sources/rust-clippy/clippy_lints/src/derive/derive_ord_xor_partial_ord.rs

## Purpose
This file implements the helper check for `DERIVE_ORD_XOR_PARTIAL_ORD`. It reports types where `Ord` and `PartialOrd` are inconsistently derived versus manually implemented.

## Important APIs and Data Structures
- `check(cx, item, trait_ref, ty, adt_hir_id, ord_is_automatically_derived)` is the entry point called by the parent derive lint logic.
- It uses rustc diagnostic/lang items for `Ord` and `PartialOrd`.
- It uses `fulfill_or_allowed` to respect lint allowance or expectation state on the ADT.

## Control Flow
The check first verifies the current trait reference is `Ord` and the lint is not allowed for the target ADT. It then iterates all relevant `PartialOrd` impls for the same type. If the `PartialOrd` implementation has the same automatic-derived status as the `Ord` implementation, it is ignored. Otherwise, for `impl PartialOrd<Self> for Self`, it emits a diagnostic explaining which trait is derived and which is explicit, and notes the local `PartialOrd` impl span when available.

## Dependencies
The file uses Clippy diagnostics and `fulfill_or_allowed`. Rustc dependencies include HIR items and trait refs, HIR IDs, late context, type queries, implementation iteration, diagnostic items, and language items.

## Integration Points
This file is not a standalone lint pass. It is a submodule helper under `derive` and imports `DERIVE_ORD_XOR_PARTIAL_ORD` from the parent module. The parent derive lint supplies the current trait impl context and whether `Ord` was automatically derived.

## Risks
The logic only cares about same-type `PartialOrd<Self>` implementations. More complex generic or cross-type partial ordering impls are intentionally ignored. Correct behavior depends on rustc accurately marking automatically derived impls.

## Test and Build Signals
Tests should cover derived `Ord` with manual `PartialOrd`, manual `Ord` with derived `PartialOrd`, both manual, both derived, cross-type `PartialOrd`, local note spans, and allowed/expected lint attributes. Build signals include changes to relevant impl iteration and automatic derive metadata.
