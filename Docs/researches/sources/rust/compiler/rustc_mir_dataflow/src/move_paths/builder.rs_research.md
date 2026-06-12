# Research: sources/rust/compiler/rustc_mir_dataflow/src/move_paths/builder.rs

## Purpose

`builder.rs` constructs `MoveData` by walking a MIR body, creating move paths for tracked places, and recording move-out and initialization events at MIR locations.

## Important APIs and Data Structures

- `MoveDataBuilder<'a, 'tcx, F>` holds the body, current location, `TyCtxt`, accumulating `MoveData`, and a type filter.
- `new_move_path` allocates a tree node plus aligned path/init maps.
- `gather_moves` is the entry point used by `MoveData::gather_moves`.
- Builder methods include `move_path_for`, `create_move_path`, `gather_args`, `gather_statement`, `gather_rvalue`, `gather_terminator`, `gather_operand`, `gather_move`, `record_move`, and `gather_init`.

## Control Flow

Construction starts by creating root move paths for non-deref-temp locals whose types pass the filter. Arguments are recorded as deep inits. The body walk sets `builder.loc` for each statement and terminator. Assignments create destination paths, record deep inits, and scan RHS operands for moves. `StorageDead` records a move for the local. Calls record operand moves and a `NonPanicPathOnly` init for the destination if a normal target exists. Yield and inline asm outputs record inits.

`move_path_for` follows projections, stopping at references/raw pointers, unsupported projections, error types, filtered-out types, or ADTs with destructors. Unions collapse field moves to the union path. Front subslice patterns are expanded into constant-index child paths.

## Dependencies

The file depends on MIR statements, rvalues, operands, terminators, inline asm operands, rustc type inspection, `TypeVisitableExt`, `span_bug`, `SmallVec`, and the move-path data types from `mod.rs`.

## Integration Points

All move-path-based analyses depend on this builder for sound path trees and event maps. `CopyForDeref` handling populates `UnDerefer` so later lookups can relate deref temps back to original places.

## Risks

Move-path construction is highly sensitive to MIR shape. Incorrectly tracking places behind references would be unsound for borrow checking. Missing a move or init event directly affects drop flags and initialization diagnostics. `NonPanicPathOnly` call destinations must stay separate from unwind effects.

## Test and Build Signals

Signals include move/borrow-checker tests for partial moves, deref temps, union fields, array subslices, call destinations with unwind, inline asm outputs, and `StorageDead`. Exhaustive statement and terminator matches catch new MIR variants needing move-data handling.
