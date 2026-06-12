# Research: sources/rust/compiler/rustc_hir_id/src/lib.rs

## Purpose

This library defines compact HIR identity types split out from `rustc_hir`. It provides owner-level ids, local ids within an owner, full `HirId`s, stable hashing support, and map/set collection aliases.

## Important APIs and Data Structures

- `OwnerId { def_id: LocalDefId }` identifies an item-like HIR owner.
- `HirId { owner: OwnerId, local_id: ItemLocalId }` identifies a node within the current crate HIR.
- `ItemLocalId` is a dense index newtype for nodes within one owner.
- `CRATE_HIR_ID` and `CRATE_OWNER_ID` identify the crate root.
- `HirId::INVALID` and `ItemLocalId::INVALID` are sentinel values.
- `HirId::{expect_owner, as_owner, is_owner, make_owner}` provide owner conversions and checks.
- Collection macros define `HirIdMap`, `HirIdSet`, `ItemLocalMap`, and `ItemLocalSet`.

## Control Flow

The file is mostly type and trait definitions. `OwnerId` converts to `HirId` by using local id zero and converts to `DefId` through `to_def_id`. `HirId` owner helpers check whether `local_id` is zero. Stable hashing routes `OwnerId` through the stable `DefPathHash`, while `ItemLocalId` declares stable ordering because its encoded numeric value is stable within an owner.

## Dependencies

The crate depends on stable hashing traits from `rustc_data_structures`, dense index support from `rustc_index`, derive macros from `rustc_macros`, and definition identity types from `rustc_span::def_id`.

## Integration Points

These ids are shared by HIR maps, type checking, diagnostics, incremental compilation, and any compiler crate that needs node identity. The explicit negative impls for `Ord` and `PartialOrd` on `HirId` protect incremental compilation from accidentally depending on unstable global ordering.

## Risks

Implementing ordering for `HirId` would be a correctness risk for incremental compilation. Misusing `INVALID` sentinels as real ids can corrupt map lookups. `expect_owner` asserts local id zero, so callers must not apply it to arbitrary nodes. Stable hash behavior must remain based on def-path keys rather than local numeric allocation details.

## Test/Build Signals

Signals include successful compilation with unstable features enabled, stable hashing tests in dependent crates, no incremental-compilation regressions from HIR id ordering, and dense map/set users accepting `ItemLocalId` indices starting at zero.
