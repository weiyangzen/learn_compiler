# Research: sources/rust/compiler/rustc_mir_dataflow/src/un_derefer.rs

## Purpose

`un_derefer.rs` records and replays deref-temp chains introduced by MIR deref separation so move-path lookup can reason about the original projected place rather than only the temporary.

## Important APIs and Data Structures

- `UnDerefer<'tcx>` maps deref-temp `Local`s to chains of `PlaceRef`s.
- `insert` records that a local represents a `CopyForDeref` of another place, extending any existing chain.
- `deref_chain` returns the recorded chain for a local.
- `iter_projections` yields projections across the deref chain plus the final place.
- `ProjectionIter` and `SlicePlusOne` implement the iterator mechanics.

## Control Flow

When the move-data builder sees `Assign(deref_temp, CopyForDeref(reffed))`, it records the relationship. Later, lookup calls `iter_projections`, which walks each stored place and then the final queried place, yielding `(partial_place, projection_elem)` pairs in order. Bare locals without projections produce no iterator items.

## Dependencies

The file depends on MIR `Local`, `PlaceRef`, `PlaceElem`, and `FxHashMap`.

## Integration Points

`move_paths::builder` populates `UnDerefer`; `MovePathLookup::find` and `move_path_for` consume `iter_projections` so move paths account for deref-separator transformations.

## Risks

The chain must preserve projection order exactly. Incorrect chain handling can make move-path lookup miss or misclassify moves through deref temps. The iterator assumes non-bare places have at least one projection.

## Test and Build Signals

Signals include borrow-checker and move-data tests involving `CopyForDeref`, box dereferences, and deref temps. Debug assertions and compiler tests should catch malformed bare-local chains.
