# Research: sources/rust/compiler/rustc_mir_dataflow/src/move_paths/mod.rs

## Purpose

`move_paths/mod.rs` defines the canonical move-path data model used to track initialization and move-out state for MIR places and subplaces.

## Important APIs and Data Structures

- Index types: `MovePathIndex`, `MoveOutIndex`, and `InitIndex`.
- `MovePath<'tcx>` stores a tree node with parent, first child, next sibling, and canonical `Place`.
- `MoveData<'tcx>` stores move paths, move-outs, location/path maps, reverse lookup, inits, and init maps.
- `LocationMap<T>` indexes per-`Location` data.
- `MoveOut`, `Init`, `InitLocation`, and `InitKind` describe move and initialization events.
- `MovePathLookup` maps locals and projections to move paths.
- `LookupResult`, `MoveSubPath`, and `MoveSubPathResult` model lookup precision and supported projections.

## Control Flow

`MovePathLookup::find` starts from a local move path, iterates projections through `UnDerefer`, maps each projection to a `MoveSubPath`, and either returns an exact path or the nearest known parent. `MoveData::gather_moves` delegates construction to `builder.rs`. Tree helpers walk parents, children, or breadth-first descendants. `MoveData::base_local` climbs parents to the root local.

## Dependencies

The file depends on MIR `Place` and `Location` types, rustc index vectors, `FxHashMap`, ABI field/variant indices, `TyCtxt`, `Span`, `SmallVec`, Polonius atom support, and `UnDerefer`.

## Integration Points

Initialized/uninitialized analyses, drop-flag effects, `rustc_peek`, and formatting all consume `MoveData`. `MovePathIndex` can be used as a Polonius atom, and Graphviz/debug formatting prints move paths through `HasMoveData`.

## Risks

Projection support is intentionally selective. Indexing through runtime indices, from-end constant indices, and from-end subslices stops tracking; subslices from the front are split into disjoint constant indices in the builder. A `Parent` lookup must be treated conservatively by consumers.

## Test and Build Signals

Signals include borrow-checker and move-checker behavior for partial moves, arrays, unions, boxes, and deref temps. Build errors surface when MIR projection kinds change or when index-map invariants are broken.
