# Research: sources/rust/compiler/rustc_mir_dataflow/src/impls/initialized.rs

## Purpose

`initialized.rs` implements dataflow analyses over move paths: places that may be initialized, places that may be uninitialized, and initialization events that may ever have occurred without an intervening `StorageDead`.

## Important APIs and Data Structures

- `MaybePlacesSwitchIntData` captures enum place and branch variant indices for `SwitchInt` edge effects.
- `MaybeInitializedPlaces` tracks reachable sets of initialized `MovePathIndex` values.
- `MaybeUninitializedPlaces` tracks maybe-uninitialized `MovePathIndex` values.
- `EverInitializedPlaces` tracks `InitIndex` values used for assignment-to-immutable checks.
- `MaybeUninitializedPlacesDomain` and `EverInitializedPlacesDomain` are `MixedBitSet` aliases.
- Builder-style options include inactive-variant handling and unreachable-unwind skipping.

## Control Flow

All three analyses are forward. Maybe-init starts unreachable, initializes the start block with argument paths present, and applies `drop_flag_effects_for_location` so absent kills bits and present gens bits. Maybe-uninit starts with all paths uninitialized except arguments; the same drop-flag events are inverted. Both apply successful call-return effects to mark return places initialized, and both can apply enum `SwitchInt` edge effects when precise enum drop elaboration is enabled.

`MaybePlacesSwitchIntData::new` recognizes the MIR pattern `discriminant(enum_place)` followed by `SwitchInt` and maps switch values back to `VariantIdx`. `EverInitializedPlaces` gens statement and terminator inits, handles `NonPanicPathOnly` only on successful call return, and kills all prior init records for a local on `StorageDead`.

## Dependencies

The file depends on `MoveData`, move-path lookup, init metadata, drop-flag helper functions, MIR terminator edges, `TyCtxt`, enum discriminants, `MaybeReachable`, `MixedBitSet`, and tracing instrumentation.

## Integration Points

Borrow checking, drop elaboration, `rustc_peek`, and MIR transforms consume these analyses through `impls` exports. `MaybeInitializedPlaces::is_unwind_dead` can remove unreachable unwind edges for drops when the dropped place is not maybe live.

## Risks

Complement relationships between maybe-init and maybe-uninit are easy to misread: definite facts require consulting the opposite analysis. Enum edge precision depends on a specific discriminant statement pattern and option gates. `NonPanicPathOnly` must not initialize unwind paths. Mutable borrow handling in maybe-init intentionally marks children initialized under precise enum drop elaboration.

## Test and Build Signals

Signals include `rustc_peek` UI tests for maybe-init/uninit, drop elaboration tests for partial moves and enum variants, borrow-checker tests around call unwinds, and immutable reassignment tests using ever-init. Exhaustive MIR matches and `assert_matches!` catch some terminator-shape drift.
