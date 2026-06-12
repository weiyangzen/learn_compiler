# Research: sources/rust/compiler/rustc_borrowck/src/used_muts.rs

## Purpose

This file refines the borrow checker's `used_mut` set so the `unused_mut` lint does not warn in cases that MIR borrow checking knows should count as meaningful mutable use. It handles temporary mutable locals involved in assignments from user locals and treats never-initialized mutable locals as used to avoid misleading lint output for unreachable-code situations.

## Important APIs and Data Structures

- `MirBorrowckCtxt::gather_used_muts` is the entry point. It receives `temporary_used_locals` and `never_initialized_mut_locals`, walks the MIR, and updates `self.used_mut`.
- `GatherUsedMutsVisitor` is a MIR visitor with access to the temporary-used local set, mutable never-initialized set, and enclosing borrow-check context.
- `remove_never_initialized_mut_locals` removes locals that are assigned or used as call destinations, leaving only mutable locals that were never initialized.
- `visit_local` propagates used-mut status from assignments into temporary used locals back to user-declared source locals using move-data paths.

## Control Flow

`gather_used_muts` constructs `GatherUsedMutsVisitor`, walks the body, then unions the remaining `never_initialized_mut_locals` into `self.used_mut`. During the walk, assignments and call destinations remove their destination local from the never-initialized set. When a visited local is in an assignment context and is a temporary known to be used mutably, the visitor consults `move_data.loc_map` for moves at that location, resolves each move path, and inserts the source user local into `used_mut` if the move path is a local.

## Dependencies

The file depends on MIR visitor traits, `PlaceContext`, MIR `StatementKind::Assign`, `TerminatorKind::Call`, move data stored on `MirBorrowckCtxt`, and `FxIndexSet` for deterministic local sets. It uses tracing for debug output. It does not perform borrow checking itself; it consumes results and metadata computed by the borrow-check pipeline.

## Integration Points

This logic integrates with the `unused_mut` lint by adjusting `MirBorrowckCtxt.used_mut` before lint reporting. It also integrates with move data to identify which user local was assigned into a temporary. The comments call out a rare closure upvar case and issue `#55344` for unreachable-code initialization behavior, making this file a bridge between MIR analysis and user-facing lint quality.

## Risks

The visitor's correctness depends on `PlaceContext::is_place_assignment`, move-data location maps, and the assumption that assignment into a tracked temporary corresponds to a source local that should count as mutably used. `remove_never_initialized_mut_locals` uses `swap_remove`, with an explicit FIXME questioning whether that is correct; this matters if order or precise set behavior becomes relevant. Over-marking locals suppresses legitimate `unused_mut` lints, while under-marking creates false positives.

## Test and Build Signals

Signals should come from UI tests for `unused_mut`, especially mutable closure upvars, temporaries, unreachable code, locals that are never initialized, and call destinations. Build coverage is provided by `rustc_borrowck`. There are no direct tests in this file.
