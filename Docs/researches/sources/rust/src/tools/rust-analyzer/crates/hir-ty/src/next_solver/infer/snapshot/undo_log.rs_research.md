# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/snapshot/undo_log.rs

## Purpose

This file defines the unified undo log for next-solver inference snapshots. It records reversible operations across opaque type storage, type variables, const/int/float/region unification tables, region constraints, and pushed region obligations or assumptions.

## Important APIs and Data Structures

- `Snapshot { undo_len }` marks a position in the log.
- `UndoLog<'db>` enumerates all undoable inference mutations.
- `InferCtxtUndoLogs<'db>` stores log entries and the number of open snapshots.
- `impl_from!` converts specific table undo records into the unified `UndoLog`.
- `Rollback<UndoLog<'db>> for InferCtxtInner<'db>` applies reverse operations.
- `InferCtxtInner::{rollback_to, commit}` implement log unwinding and commit cleanup.

## Control Flow

When any participating table mutates inside an open snapshot, `UndoLogs::push` or `extend` appends a converted `UndoLog` entry. `rollback_to` asserts a valid open snapshot, pops and reverses entries until the saved `undo_len`, finalizes type-variable rollback, verifies root snapshot cleanup, and decrements the open snapshot count. `commit` clears logs for the root snapshot because no outer rollback can observe them, then decrements the snapshot count.

## Dependencies

The file depends on `ena` snapshot/unification undo types, `rustc_type_ir` integer and float variable IDs, local opaque type storage, `ConstVidKey`, `RegionVidKey`, `InferCtxtInner`, `region_constraints`, and `type_variable`.

## Integration Points

`snapshot/mod.rs` owns the public snapshot lifecycle and stores `undo_log::Snapshot` inside `CombinedSnapshot`. Region constraints and unification tables use this log through `with_log`. Opaque type storage and region obligation/assumption vectors use custom `UndoLog` variants.

## Risks

Every mutation that should roll back must push the correct log entry only when a snapshot is open. Missing entries cause speculative state leaks; extra entries can reverse committed state. The log assumes stack discipline, checked by `assert_open_snapshot`. Region constraint storage must exist when region undo entries are reversed. Root snapshot commit/rollback invariants require `undo_len == 0`.

## Test and Build Signals

Signals include rollback of each `UndoLog` variant, nested snapshot behavior, clearing logs on root commit, reverse order restoration, assertions when region pushes cannot be popped, and snapshot-specific queries for region constraints or opaque type additions.
