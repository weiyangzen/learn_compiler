# Research: sources/rust/compiler/rustc_mir_dataflow/src/impls/storage_liveness.rs

## Purpose

`storage_liveness.rs` implements analyses over MIR local storage state: maybe storage live, maybe storage dead, and whether storage is required to remain observable at a location.

## Important APIs and Data Structures

- `always_storage_live_locals` returns locals without any `StorageLive` or `StorageDead`.
- `MaybeStorageLive` tracks locals whose storage may be live.
- `MaybeStorageDead` tracks locals whose storage may be dead.
- `MaybeRequiresStorage` tracks locals whose storage cannot be removed without changing observable behavior.
- `BorrowedLocalsResults` is a `ResultsCursor` over `MaybeBorrowedLocals`.
- `MoveVisitor` kills moved locals only when they are not borrowed before the move.

## Control Flow

`MaybeStorageLive` starts with always-live locals and arguments live, then gens on `StorageLive` and kills on `StorageDead`. `MaybeStorageDead` starts with variables and temps dead except always-live locals and flips the same statement effects.

`MaybeRequiresStorage` uses early effects to mark storage required during a statement or terminator if a local is borrowed, assigned, used as a call destination, or used as inline-asm output. Primary effects then call `check_for_move`, which visits moves at the location and kills a local when the borrowed-local cursor says it was not borrowed before that move. Call and inline-asm destinations are killed for unwind propagation and re-genned by successful return edge effects.

## Dependencies

The file depends on MIR statements, terminators, inline asm operands, visitor APIs, `DenseBitSet`, `Cow`, `RefCell`, `MaybeBorrowedLocals`, `ResultsCursor`, and framework `Analysis`/`GenKill`.

## Integration Points

These analyses inform generator/coroutine storage layout and MIR optimizations that need to know whether local storage is live or observable. `MaybeRequiresStorage` composes with `MaybeBorrowedLocals` results, so it depends on a prior analysis cursor.

## Risks

The early/primary split is essential: a local may require storage during a statement but not after a move. Borrowed-local cursor seeks must query the state before the move effect. Call and inline asm outputs differ between unwind and success paths; applying them at the wrong point can keep or remove storage incorrectly.

## Test and Build Signals

Signals include coroutine layout tests, storage marker tests, borrow/move interaction tests, and inline asm output behavior. Exhaustive matches over statement and terminator variants catch new MIR forms that need storage semantics.
