# Research: sources/rust/compiler/rustc_infer/src/infer/snapshot/undo_log.rs

## Purpose
This file defines the unified undo log used by inference snapshots. It records reversible mutations from type, const, int, float, region, projection, opaque type, and obligation-related storage.

## Important APIs/Data Structures
`Snapshot` stores an undo-log length marker. `UndoLog` is the central enum for all reversible inference mutations. `InferCtxtUndoLogs` holds the log vector and the number of open snapshots. `Rollback<UndoLog>` for `InferCtxtInner` dispatches each undo entry to the owning storage.

## Control Flow
When a snapshot is active, storage wrappers push typed undo entries that convert into the central `UndoLog`. `rollback_to` pops entries down to the snapshot marker, reversing each mutation, finalizes type-variable rollback, checks root-snapshot invariants, and decrements open snapshot count. `commit` discards logs only for the root snapshot and otherwise leaves outer-snapshot logs intact. Helper iterators inspect logs after a snapshot marker for region constraints or opaque type changes.

## Dependencies
The implementation depends on `rustc_data_structures::undo_log`, snapshot-vector and unification-table undo records, region constraint undo records, type variable undo records, projection cache undo records, and opaque type storage types from `rustc_middle::ty`.

## Integration Points
All inference storage that mutates under a snapshot writes into this log. `snapshot/mod.rs` uses `start_snapshot`, `rollback_to`, and `commit`; region and opaque snapshot queries inspect slices of this log.

## Risks
Every new undoable inference mutation must add a correct enum variant and rollback arm. Missing rollback for a pushed vector entry or overwritten solver constraint can corrupt speculative inference state. Root snapshot commit/rollback invariants rely on nested snapshots being consumed in order.

## Test/Build Signals
Signals include snapshot rollback tests across type variables, projection cache behavior, opaque type inference, and solver region constraints. Compiler bootstrap stresses nested snapshots heavily.
