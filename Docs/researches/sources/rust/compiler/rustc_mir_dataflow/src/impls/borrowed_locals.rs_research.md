# Research: sources/rust/compiler/rustc_mir_dataflow/src/impls/borrowed_locals.rs

## Purpose

`borrowed_locals.rs` implements a forward analysis that tracks locals that may have an outstanding pointer or reference to them. It is a limited alias-analysis aid and explicitly ignores fake borrows.

## Important APIs and Data Structures

- `MaybeBorrowedLocals` implements `Analysis<Domain = DenseBitSet<Local>>`.
- `TransferFunction<'a, T>` is a MIR visitor parameterized by any `GenKill<Local>`.
- `MaybeBorrowedLocals::transfer_function` exposes the visitor wrapper to related analyses.
- `borrowed_locals(body)` computes the set of locals ever borrowed in a body while ignoring invalidation.

## Control Flow

The analysis starts with no borrowed locals. Statement and terminator effects visit MIR uses. `StorageDead(local)` kills the local because pointers to its storage are invalidated. Ref, raw pointer, and reborrow rvalues gen the base local when the borrowed place is direct. `Drop` terminators also gen direct dropped locals because custom drop glue may expose a `&mut self`-derived pointer.

The standalone `borrowed_locals` helper reuses the same visitor but implements `kill` as a no-op, yielding an ever-borrowed set.

## Dependencies

The file depends on MIR visitor APIs, `DenseBitSet`, MIR `Rvalue`, `BorrowKind`, `TerminatorKind`, and framework `Analysis`/`GenKill`.

## Integration Points

`MaybeRequiresStorage` uses `MaybeBorrowedLocals` results to avoid removing storage for moved locals that may still be observed through a borrow. Liveness documentation warns that live-local results should usually be considered alongside borrowed-local information.

## Risks

This is not a borrow-checking analysis because fake borrows are ignored. It is field-insensitive and skips indirect borrowed places. The drop-glue conservatism may over-approximate borrowed locals but avoids unsound storage removal around destructors.

## Test and Build Signals

Signals include coroutine layout/storage tests, storage-liveness behavior around borrows and drops, and compiler tests ensuring fake borrows do not affect this analysis. Build errors should appear when MIR rvalue or terminator variants change due to exhaustive matches.
