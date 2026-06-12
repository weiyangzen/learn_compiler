# Research: sources/rust/compiler/rustc_mir_transform/src/remove_uninit_drops.rs

## Purpose
`RemoveUninitDrops` removes `Drop` terminators for places known to be uninitialized at that point. It is required before const checking to avoid making const checking depend on full drop elaboration.

## Important APIs/Data Structures
The pass uses `MoveData`, `MaybeInitializedPlaces`, `MixedBitSet<MovePathIndex>`, `LookupResult`, and recursive helpers `is_needs_drop_and_init` and `variant_needs_drop`.

## Control Flow
`run_pass` gathers move data for drop-needed types, runs maybe-initialized dataflow, and scans every `Drop` terminator. For exact move paths, it seeks dataflow to before the terminator and recursively determines whether the place or any drop-needed field may be initialized. Blocks whose drops are unnecessary are collected and later rewritten from `Drop` to `Goto` to the original target.

## Dependencies
The file depends on MIR terminators, type `needs_drop`, ADT/tuple field introspection, `FieldIdx`, and move-path dataflow helpers including `move_path_children_matching`.

## Integration Points
It runs before const checking and is described as redundant with drop elaboration but intentionally earlier. It preserves the drop successor path while removing the destructor action.

## Risks
The recursion intentionally handles only cases relevant to const contexts, not every case supported by drop elaboration. If move path lookup is not exact, the pass conservatively leaves the drop alone. Incorrect field initializedness would remove required drops.

## Test/Build Signals
Signals include const-checking regressions around partially moved values, drop-elaboration comparison tests, and dataflow validation for structs, tuples, enums, unions, and `ManuallyDrop`.
