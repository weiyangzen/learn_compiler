# Research: sources/rust/compiler/rustc_mir_dataflow/src/drop_flag_effects.rs

## Purpose

`drop_flag_effects.rs` centralizes how MIR events change synthetic drop-flag state for move paths. It converts function arguments, moves, drops, assignments, and inactive enum variants into `Present` or `Absent` updates over `MovePathIndex` values.

## Important APIs and Data Structures

- `DropFlagState::{Present, Absent}` models whether a tracked place needs dropping.
- `move_path_children_matching`, `on_all_children_bits`, and `on_lookup_result_bits` traverse `MoveData` move-path trees.
- `drop_flag_effects_for_function_entry` marks argument move paths as present.
- `drop_flag_effects_for_location` applies move-outs, `Drop` terminators, and initialization events at a `Location`.
- `InactiveVariants` and `on_all_inactive_variants` support enum-discriminant-sensitive drop elaboration.

## Control Flow

Function entry iterates `body.args_iter()`, looks up each argument in `MoveData.rev_lookup`, and marks exact paths plus descendants present. Location processing first marks every move recorded in `move_data.loc_map[loc]` absent, then treats explicit `Drop` terminators as making the dropped path absent, then applies inits from `init_loc_map[loc]` as present. Deep inits recurse through children, shallow inits affect only the path, and `NonPanicPathOnly` is skipped by this local helper.

For enum switches, `on_all_inactive_variants` finds the enum move path, inspects downcast children, filters by active/inactive variant policy, and recursively visits all descendant paths for matching inactive variants.

## Dependencies

The file depends on MIR `Body`, `Location`, `TerminatorKind`, `PlaceElem`, `VariantIdx`, `SmallVec`, tracing, and the local move-path model: `MoveData`, `MovePathIndex`, `LookupResult`, and `InitKind`.

## Integration Points

`impls/initialized.rs` uses these helpers to implement maybe-initialized and maybe-uninitialized transfer functions. `lib.rs` re-exports the public helpers for other compiler crates. The inactive-variant path is gated by options in the initialized analyses and supports precise enum drop elaboration.

## Risks

Move and init ordering matters: moves are applied before inits at the same location. Incorrect child traversal would desynchronize aggregate fields from their parent drop flags. `LookupResult::Parent` intentionally avoids child updates for untracked values; changing that could create false precision. Variant handling assumes enum child move paths end in a downcast projection.

## Test and Build Signals

Relevant signals are MIR dataflow UI tests that exercise `MaybeInitializedPlaces`, `MaybeUninitializedPlaces`, drops after moves, partial aggregate assignments, explicit `Drop` terminators, and enum switch/drop elaboration. Build failures are likely if MIR terminator or projection shapes change.
